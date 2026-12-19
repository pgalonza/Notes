---
title: "Files"
draft: false
description: "Essential Linux file operations: encoding conversion, file type detection, ELF analysis, comparison, merging, cleaning, inode inspection, and integrity checking with md5sum for system administrators."
summary: "A handy collection of command‑line utilities for everyday file manipulation, inspection, and verification on Linux systems."
---

{{< toc >}}

## Inspection

Determine encoding and file type:

```bash
file -bi <file_name>
```

Determine file type:

```bash
file <file_name>
```

Display file or file system information:

```bash
stat <file path|filesystem path>
```

Display ELF-file information:

```bash
readelf -a <file path|filesystem path>
```

Show the header of a file:

```bash
cat /usr/bin/python3.9 | hexdump -C | head
```

Show all symbols, including line endings and tabs:

```bash
cat -A <file_name>
```

Display in hexadecimal:

```bash
hexdump -C <file_name>
xxd <file_name>
```

Display the assembler mnemonics for the machine instructions:

```bash
objdump -d <file_name>
```

Show the filesystem where a file resides:

```bash
df <file path>
```

Show inodes:

```bash
ls -i <file path>
```

Locale of a binary:

```bash
type -a <command>
whereis <command>
which <command>
command -v <command>
```

## Conversion and editing

Convert encoding:

```bash
iconv -f cp1251 -t utf8 <file_name>
```

Translate or delete characters:

```bash
tr <set1> <set2>
```

Replace text in all files:

```bash
sed -i 's/old_text/new_text/g' *
```

## Comparison and merging

Compare files:

```bash
comm <file1> <file2>
diff <file1> <file2>
```

Merge files:

```bash
paste <file1> <file2>
```

## Clean a file

```bash
truncate -s 0 <file_name>
echo '' > <file_name>
> <file_name>
cat /dev/null > <file_name>
true | tee <file_name>
dd if=/dev/null of=<file_name>
shred <file_name>
shred -zu <file_name>
```

## Integrity

Find changed files using md5:

```bash
find . -type f -exec md5sum {} \; > checklist.chk
md5sum -c checklist.chk
```

## Output and extraction

Output starting with a byte:

```bash
tail -c +<number of bytes> <file_name>
```

Print only matching parts:

```bash
grep -Eo "pattern" <file> | sort | uniq
```

Multiline command:

```bash
{
  <command>
} > <file name>
```

Create a file with content:

```bash
echo "<content>" > <file name>
printf "<content>" | tee <file name>
```

Split a file:

```bash
split -b <size> <file name> <prefix>_
```

## Search in files

```bash
find -name "*.c" -type f | xargs grep open
grep -R open --include="*.c" .
```

## Ldd

Show shared object dependencies:

```bash
ldd /path_to_object
```

## TAR

Create archive:

```bash
tar -cvpzf archive.tar.gz /forpack
```

Unpack archive:

```bash
tar -xzvf archive.tar.gz
tar -xfvj archive.tar.bz2 -C /var/www
```

View archive:

```bash
tar -tf archive.tar
```

## Tree

Show the directory tree to depth 2, directories only:

```bash
tree -d -L 2
```

## Cp

Copy with attributes, mode, ownership and timestamps:

```bash
cp -rp /source /destination
```

Copy preserving all parameters (archive mode):

```bash
cp -a /source /destination
```

Backup:

```bash
cp <file name>.txt{,.bak}
```

## Shred

Overwrite a file and delete:

```bash
shred -zvu -n 10 <file_name>
```

Overwrite a file:

```bash
shred -zv -n 10 <file_name>
```

Overwrite a partition:

```bash
shred -fvz /dev/sdXX
```

## Tail

Terminate `tail` when the process exits:

```bash
tail -f <file name> --pid=<PID>
```

Wait until the file exists:

```bash
tail -f <file name> --retry
```

## Install

Create a directory:

```bash
install -d <path>
```
