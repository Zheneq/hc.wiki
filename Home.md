# Branches
* `server`: main branch
* `client`: vanilla client code (or as close to it as possible)

# Comments
## At the beginning of the file
* `// ROGUES`: This class has been fully patched with Rogues code
* `// SERVER`: This class has all server-only code wrapped into `#ifdef SERVER`

## Inline
I try to keep everything from both versions of the code. So, if something has been changed between the releases, it is marked with `// reactor` and `// rogues` comments (with the latter block of code usually commented out). 
`// added in rogues` and `// removed in rogues` usually designate methods, properties, or blocks of code missing in one of the versions completely.
Irrelevant code is commented out but stays in the file for future reference.
Original code is marked with `// custom`.