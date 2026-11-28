# setup-mise

Installs a hash pinned [mise](https://mise.jdx.dev) release.

```yaml
- uses: ByteZ1337/setup-mise@v1.0.0
  with:
    version: v2026.11.14
    sha256: fdf945a962cd4a3217f8f6bc8d6bbbbd1c600d0b252cbd05f87652887e020baa
```

Hash is the matching `mise-v<version>-<target>.(tar.xz|zip)` line of the release's `SHASUMS256.txt`:

```sh
gh release download v<version> -R jdx/mise -p SHASUMS256.txt -O - | grep 'linux-x64\.tar\.xz'
```

Auto-detects `linux-x64`, `linux-arm64`, `macos-x64`, `macos-arm64`, `windows-x64`, and `windows-arm64` by default, or pass `target` explicitly (e.g. `linux-x64-musl`).
