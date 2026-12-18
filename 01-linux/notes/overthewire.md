# Notes

Add your notes here as you progress through this module.

## Template

When creating a new note, you can use this structure:

```markdown
# Topic Name

## Key Concepts

- Point 1
- Point 2

## Commands

`command` - what it does

## Examples

(code examples)

## What I Learned

(your own summary)
```

## Your Notes

- Over The Wire commands

## Commands
- `find`
- `sort`
- `uniq`
- `wc`
- `strings`
- `base64`
- `xxd`
- `gzip`
- `bzip2`
- `tar`
- `scp`
- `ssh`

## Examples
- `find / -type f -user bandit7 -group bandit6 -size 33c -name "*.password"`
    Finds a file in the root folder with bandit7 as user perms and bandit6 as group perms       , filesize of 33 bytes, strictly with the file extension of ".password"
- `sort -u file.txt` - sorts the data in file.txt alphabetically and removes duplicates
- `uniq -u file.txt` - displays lines that occur only once
- `sort file.txt | uniq -u` - sorts the data alphabetically then passes it to `uniq`
    as input which then uses the `-u` option to check only ONE occurrance of a line
- `wc -l file.txt` - counts the number of words in file.txt and stdouts it line-by-line
- `strings file.txt` - pull out the printable text first
- `strings file.txt | grep "="` - pull out the printable text first, then filter for `=`
- `cat file.txt | base64 -d` - reads the file and sends it to stdin for base64 to decode
    using `-d`. If encoding to base64, remove `-d`
- `xxd input-file output-file` - creates a hexdump
- `xxd -r input-file output-file` - reverts the hexdump to retrieve actual data in a file
- `xxd file | head` - reads the first 10 lines of contents of the hexdump file. 
    The file has a file signature in the first line of its contents.
    The file signature header is based on either the file being a `gzip` file or `bzip2` file.
    `gzip` File signature header: `\x1F\x8B\x08` aka `1f8b`.
     `bzip2` File signature header: `452a` = BZ, `68` = h = version 2 = bzip2
- `gzip file` - compresses a file into gzip with a `.gz` extension
- `bzip2 file` - compresses a file into bzip2 with a `.bz2` extension
- `gzip -d file.gz` - decompresses a gzip file  
- `bzip -d file.bz2` - decompresses a bzip2 file
- `tar -xf file.tar` - extract an archive within a file inside this file.tar using `-xf`
- `scp -P 2220 url:file` - uses ssh to transfer data over the network. To retrieve a file
    from a remote host i.e. `scp -P <port> <user>@<IP>:<remotefilepath> <localfilepath>`.
    To send a file to a remote host, the local file path needs to be at the beginning.
- `ssh -i sshkey.private hello@url.org -p 2220` - ssh into a server using a private key
