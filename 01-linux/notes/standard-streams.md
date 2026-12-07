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

# Topic Name
Standard Streams

## Key Concepts
- Inputting and outputting data or commands through a stream consisting of:
    stdin
    stdout
    stderr
- Redirecting such streams to the terminal or files
- Redirecting stderror and stdout to be discarded (not read in terminal nor a file)
## Commands
`cat`
`echo`
`2>`
`&>`
`/dev/null`

## Examples
`echo "Hello" > hello.txt` - Redirects the input to `hello.txt` as stdin
`cat < hello.txt` - reads the contents of the file and outputs to the terminal as stdout
`ls nonexistent-directory` - outputs an error to the terminal through stderror
`ls nonexistent-directory 2> error.txt` - redirects the stderror to `error.txt`
`ls nonexistent-directory existent-directory &> all-outputs.txt` - redirects both stderror and stdout to `all-outputs.txt`
`ls nonexistent-directory 2> /dev/null` - this discards the stderr so it isn't read in the terminal nor in a file
`ls nonexistent-directory existent-directory &> /dev/null` - this discards both stderr and stdout
## Your Notes

- [ ] Add your first note

