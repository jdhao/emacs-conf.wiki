`makeinfo` on macOS is too old. We should update to a new version.

```
brew install texinfo
```

Then update the PATH variable:

```bash
export PATH="/usr/local/opt/texinfo/bin:$PATH"
```

