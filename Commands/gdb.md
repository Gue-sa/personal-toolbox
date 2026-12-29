# Commands : GDB

## Batch execution

```shell
gdb -q -nx -batch -ex <gdb command> -- args <target>
```

(repeat `-ex <gdb command>` as many times as needed, or directly pass a file containing the commands with `-x <file>`)