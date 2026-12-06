# How to Reproduce

1. Make sure `symlink` is a broken symlink.
2. Run `biome ci`.
3. Behold:

```console
$ biome ci
symlink fs/dereferencedSymlink ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ⚠ Dereferenced symlink.

    Caused by:
      No such file or directory (os error 2)

  ℹ Biome encountered a file system entry that is a broken symbolic link.


Checked 3 files in 2ms. No fixes applied.
Found 1 warning.
```
