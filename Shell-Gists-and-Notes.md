## Encode and decode files with base64

```bash
$ base64 filename > outputfile
```

```bash
$ base64 --decode filename > outputfile
```

## Clone existing KVM virtual machine

```bash
# virt-clone --original {Domain-Vm-Name-Here} --name {New-Domain-Vm-Name-Here}
```

[source](https://www.cyberciti.biz/faq/how-to-clone-existing-kvm-virtual-machine-images-on-linux/)

## Get docker container's IP address from the host

```bash
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name_or_id
```

[source](https://stackoverflow.com/a/20686101)

## List content of a tar-ed file without extracting

```bash
# Content of a .tar file
tar -tvf file.tar

# Content of a .tar.gz or .tgz file
tar -tzvf file.tgz

# Content of a .tar.bz2 or .tbz file
tar -tjvf file.tar.bz2

# Content of a .tar.xz or .txz
tar -tJvf file.tar.xz

# Search for a pattern of files inside a tar file
tar -tvf file.tar '*.py'
```

## Run postgres client using a docker container

```bash
# connect to an external database
docker run -it postgres:_tag_ psql -h _host_ -U _user_ -d _database_

# connect to a database in a container
docker run -it --network _some-network_ postgres:_tag_ psql -h _host_ -U _user_ -d _database_
```

## Set default editor

```bash
export EDITOR=vim
```

We can set this variable in the `.profile` or `.bashrc` file.

## `chmod` Numerical permissions

| # | Permission               |  rwx  | Binary |
|---|--------------------------|:-----:|:------:|
| 7 | read, write, and execute | `rwx` | `111`  |
| 6 | read and write           | `rw-` | `110`  |
| 5 | read and execute         | `r-x` | `101`  |
| 4 | read only                | `r--` | `100`  |
| 3 | write and execute        | `-wx` | `011`  |
| 2 | write only               | `-w-` | `010`  |
| 1 | execute only             | `--x` | `001`  |
| 0 | none                     | `---` | `000`  |

A permission have 3 numbers: owner, group and anyone else. An example, `744`
stands for; the owner can read, write and execute, group and anyone else can
read only the file.

[source](https://en.wikipedia.org/wiki/Chmod#Numerical_permissions)

## Append Current Date To Filename in Bash Shell

To get the current date in mm_dd_yyyy format, use the following date format syntax:

```bash
date +"%m_%d_%Y"
```

You can store this to a variable name:

```bash
now=$(date +"%m_%d_%Y")
```

or

```bash
now=`date +"%m_%d_%Y"`
```

Finally, you can create a filename as follows:

```bash
now=$(date +"%m_%d_%Y")
echo "Filename : /nas/backup_$now.sql"
```

You can create a shell script as follows:

```bash
#!/bin/bash
_now=$(date +"%m_%d_%Y")
_file="/nas/backup_$_now.sql"
echo "Starting backup to $_file..."
# mysqldump -u admin -p'myPasswordHere' myDbNameHere > "$_file"
```

[source](https://www.cyberciti.biz/faq/unix-linux-appleosx-bsd-shell-appending-date-to-filename/)

## How can I delete duplicate lines in a file in Unix?

```bash
$ awk '!seen[$0]++' file.txt
```

`seen` is an associative-array that Awk will pass every line of the file to. If a line isn't in the array, then `seen[$0]` will evaluate to false. The `!` is a logical NOT operator and will invert the false to true. Awk will print the lines where the expression evaluates to true. The `++` increments seen so that `seen[$0] == 1` after the first time a line is found and then `seen[$0] == 2`, and so on.
Awk evaluates everything but `0` and `""` (empty string) to true. If a duplicate line is placed in seen, then `!seen[$0]` will evaluate to false and the line will not be written to the output

[source](https://stackoverflow.com/a/1444448)

## How to check spelling at the Linux command line with Aspell

To check the spelling of a file, just type:

```bash
$ aspell check file.txt
```

[source](https://opensource.com/article/18/2/how-check-spelling-linux-command-line-aspell)

## How to use unicode characters in Windows command line?

In powershell type:

```bash
chcp 65001
```

It will change the code page to UTF-8. Also, you need to use Lucida console fonts.

(I use this to build a hakyll project on Windows)

Another answer at [Windows 10 terminal encoding](https://superuser.com/a/1170658).

[source](https://stackoverflow.com/a/388500)

## `tar` usage

```bash
$ tar -czf filename.tar.gz file-1 [file-2 file-3 ...]  # creates a tar.gz o tgz file
$ tar -ztvf filename.tar.gz                            # list the content of a tar.gz or .tgz file
$ tar -xzf filename.tar.gz                             # extract the content of a tar.gz or .tgz file
```

## How do I scroll in tmux?

`Ctrl`-`b` then `[` then you can use your normal navigation keys to scroll around (eg. `Up Arrow` or `PgDn`). Press `q` to quit scroll mode.

[source](https://superuser.com/a/209608)
