# Commands : Miscellaneous

## Generating a diff file

```shell
diff -u \
  --label a/<filename> \
  --label b/<filename> \
  <path to original file> \
  <path to modified file> \
  > <patch file name>.patch
```