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

## ENVIRONMENT VARIABLES

## Key Concepts
- Environment variables are used to read values of a command
- Can use Environment Variables to create temporary 'quick' commands to read values
    or to execute a command, to configure settings or file configurations in a system

## Commands
`export` - Creates a TEMPORARY enviroment variable in the shell. Can also be added to
    a configuration file such as .zshrc to configure the zsh shell permanently when
    booting up the shell. 
`source .zshrc` - Once creating a permanent environment variable in the configuration
    file of the shell, then make sure to `source` so that it updates properly and `exit`
    to restart the terminal

## EXAMPLES
`export MY_VAR="Hello World!"` - creates a temporary variable to output the string
    "Hello World" to the terminal by printing this command's value as `echo $MY_VAR`
 `export PATH=$PATH:/home/ubuntu` - appends a new path onto the current `$PATH`
    environment variable using `:` so when printed in the shell by `echo $PATH`,
    it will return the value of the current PATH value along with the added path value

## What I Learned
- I learned that it's useful to use environment variables, to change them temporarily
    or permanently so that such commands can be used to configure files, settings of 
    a shell/system etc.
- It enhances efficiency when working as a DevOps engineer and is a useful tool to
    incorporate when working with the shell as it allows quicker configurations
    via shell scripting

