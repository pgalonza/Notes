---
title: "GitLab CI"
draft: false
description: "GitLab CI notes"
---

{{< toc >}}

## Blocks

### Ansible

```yml
variables:
  ANSIBLE_VERBOSITY: <>
  ANSIBLE_RUN_TAGS: <>
  ANSIBLE_SKIP_TAGS: <>
  PLAYBOOK_NAME: <>
  LIMIT: <>

.ansible:
  script:
    - ansible-playbook -i "inventory/${CI_ENVIRONMENT}/hosts.yml" ${LIMIT:+--limit "$LIMIT"} "${PLAYBOOK_NAME:-${CI_PROJECT_NAME}-deploy.yml}"
```

## Shell executor

### Add a new runner for a project

Copy the runner binary under a project-specific name:

```bash
cp gitlab-runner /usr/bin/gitlab-runner-<project_name>
chmod 755 /usr/bin/gitlab-runner-<project_name>
```

Create a dedicated user:

```bash
sudo useradd --comment 'GitLab Runner' --create-home <project_name>-build --shell /bin/bash
```

Check the user:

```bash
sudo su - <project_name>-build
```

Install the runner as a service:

```bash
gitlab-runner-<project_name> install \
  --user=<project_name>-build \
  --working-directory=/home/<project_name>-build \
  --service gitlab-runner-<project_name> \
  --config /etc/gitlab-runner/gitlab-runner-<project_name>.toml
```

Register the runner:

```bash
gitlab-runner-<project_name> register --config /etc/gitlab-runner/gitlab-runner-<project_name>.toml
```

Start the runner:

```bash
systemctl start gitlab-runner-<project_name>
```

### SSH keys

SSH key preparation for jobs:

```yml
script:
  - eval $(ssh-agent -s)
  - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
  - mkdir -p ~/.ssh
  - chmod 700 ~/.ssh
  - echo "$SSH_KNOWN_HOSTS" >> ~/.ssh/known_hosts
  - chmod 644 ~/.ssh/known_hosts
```

SSH key without Docker (stop the agent in `after_script`):

```yml
script:
  - eval $(ssh-agent -s)
  - echo $SSH_AGENT_PID > ssh_agent.pid
  - echo "$SSH_PRIVATE_KEY" | tr -d '\r' | ssh-add -
  - mkdir -p ~/.ssh
  - chmod 700 ~/.ssh
  - echo "$SSH_KNOWN_HOSTS" >> ~/.ssh/known_hosts
  - chmod 644 ~/.ssh/known_hosts
after_script:
  - kill $(cat ssh_agent.pid)
```

## Rules

[Information from](https://edu.eversecure.ru/devsecops)

Run the pipeline only on merge requests:

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH
```

## Docker executor

Capabilities:

- `CAP_DAC_OVERRIDE`
- `CAP_CHOWN`
- `CAP_FOWNER`

## Troubleshooting

### Skipping cache extraction due to empty cache

_config.toml_:

```toml
cache_dir =
```

### Value type file

```toml
open(file_name, encoding='utf-8-sig')
```
