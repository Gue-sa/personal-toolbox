# Commands : Miscellaneous

## Generating a diff file

```shell
diff -u \
  --label a/xpdf/XRef.cc \
  --label b/xpdf/XRef.cc \
  <path to original file> \
  <path to modified file> \
  > <patch file name>.patch
```