Welcome to the intact Wiki!

## Basic utilities
The structure of an intact command is like this

`usage: intact [option] [filename] [newfilename]`

## Options
`-e` for encrypting a file, this option expects a valid filename

`-d` for decrypting an encrypted file, this expects a valid encrypted filename and a filename for putting decrypted text into it

`-h , --help` for help message

### To decrypt a file:

`intact -d <filename.txt> <filename.txt>`

### To encrypt a file:
`intact -e <filename.txt>`



