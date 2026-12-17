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
