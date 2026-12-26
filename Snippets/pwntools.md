# Snippets : pwntools

## SSH

### Establishing a connection

```python
s = ssh(host="...", port=..., user="...", password="...", ignore_config=True)
```

## GDB

### Debugging a process with API using tmux

```python
context.terminal = ["tmux", "splitw", "-h"]
...
io = gdb.debug(["<target>"], gdbscript="""...""", env={"SHELL": "/bin/sh"}, aslr=False|True, api=True)
```

or

```python
context.terminal = ["tmux", "splitw", "-h"]
...
p = process("<target>")
io = gdb.debug(p, gdbscript="""...""", env={"SHELL": "/bin/sh"}, aslr=False|True, api=True)
```

### Getting a register value as an int (eg. for RBP)

```python
rbp = int(str(io.gdb.parse_and_eval("$rbp")), 16)
```

## Crafting a payload

### Concatenating bytes
 All the following snippets are equivalent

```python
payload = flat({offset_1: int_or_bytes_1, offset_2: int_or_bytes_2})
```

```python
payload = flat([b"A" * offset_1, int_or_bytes_1, b"A" * offset_2, int_or_bytes_2])
```

```python
payload = b"A" * offset_1 + pack(int_or_bytes_1) + b"A" * offset_2 + pack(int_or_bytes_2)
```
(notice that `pack()` is equivalent to `p32()` or `p64()` depending on the architecture)
