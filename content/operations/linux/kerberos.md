---
title: "Kerberos"
date: 2026-12-19T12:00:00+03:00
draft: false
description: "Kerberos authentication debugging commands: GSSAPI/SPNEGO, keytab checks, KRB5_TRACE, KDC logs."
summary: "A command cheat sheet for troubleshooting Kerberos authentication in HTTP services: client, SPNEGO layer, server keytab and KDC."
tags:
  - kerberos
  - authentication
  - gssapi
  - troubleshooting
---

{{< toc >}}

## Test outside the browser

Isolate the browser first — reproduce the authentication with a tool you fully control.

```bash
# from a machine with a krb5 client and a TGT
kinit <user login>
curl --negotiate -u : -v https://<service dns>/
```

Override the SPN when the principal differs from the URL:

```bash
KRB5_PRINCIPAL=alic<user login>@<domain name> curl --negotiate -u : -v https://<service dns>/
curl --negotiate -u <user login>@<domain name> -v https://<service dns>/
```

## Client side

```bash
# trace the whole path: KDC, realm, SPN, enctype, reply
KRB5_TRACE=/dev/stderr curl --negotiate -u : -v https://<service dns>/ 2>&1 | less

# is there a TGT and when does it expire?
klist

# does the KDC issue a ticket for this SPN at all?
kvno HTTP/<service dns>
```

## HTTP layer

```bash
# watch the header exchange: server must reply 401 with WWW-Authenticate: Negotiate
curl -s -D - -o /dev/null https://<service dns>/ | grep -i negotiate

# decode a token: echo "<base64>" | base64 -d | xxd | head
```

In Wireshark use the SPNEGO dissector:

```text
http.authorization contains "Negotiate"
```

## Server side

Check the keytab and principal first:

```bash
# what is in the keytab: names, kvno, enctypes
klist -k /etc/http.keytab

# is the key alive and active on the KDC?
kinit -kt /etc/http.keytab HTTP/<service dns>

# cross-check kvno with the KDC
kvno -k /etc/http.keytab HTTP/<service dns>
```

Keytab permissions:

```bash
sudo -u www-data ls -la /etc/http.keytab
```

Apache + mod_auth_gssapi extended debug:

```apache
LogLevel auth_gssapi:debug
```

nginx + spnego module: error log at `info` level, plus trace which keytab the worker opens and with what permissions:

```bash
strace -f -e trace=openat -p <worker_pid>
```

## KDC

MIT Kerberos logs every AS/TGS request and refusal in `/var/log/krb5kdc.log`:

```bash
tail -f /var/log/krb5kdc.log
grep KDC_ERR /var/log/krb5kdc.log
```

| Code | Meaning |
| --- | --- |
| `KDC_ERR_PRINCIPAL_NOT_FOUND` | The SPN is not registered |
| `KDC_ERR_PREAUTH_FAILED` | Wrong key (password/keytab) |
| `KDC_ERR_ETYPE_NOSUPP` | The client requested an enctype the KDC does not serve |
| `KDC_ERR_SKEW` | Clock skew |

## Order of actions

1. `kinit` on the client — is there a TGT at all.
2. `kvno HTTP/<service dns>` — does the KDC issue a ticket for the required SPN.
3. `kinit -kt /path/keytab HTTP/<service dns>` on the server — is the keytab key alive.
4. `klist -k` — does the principal name in the keytab match what the client requests.
5. `curl --negotiate -v` — does SPNEGO work outside the browser.
6. `KRB5_TRACE=/dev/stderr` and server logs (`auth_gssapi:debug`) — where exactly it breaks.
7. Wireshark with the SPNEGO dissector — if everything looks correct but still fails.

Usually the fault becomes clear at steps 3–4: an SPN name mismatch, stale kvno after a password rotation, or keytab permissions.
