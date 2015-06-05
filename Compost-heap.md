This is where various obscure facts about operating systems, or garden-linux itself, will be dumped.

## Debugging shell scripts

Add the following lines to obtain debug output from a shell script:
```
exec 1<&-
exec 2<&-
exec 1<>/tmp/container-hook.log
exec 2>&1
```
Don't forget to `set -o xtrace` too.
