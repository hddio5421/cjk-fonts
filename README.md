# cjk-fonts

Lightweight GitHub Composite Action that installs Traditional Chinese **Noto Sans TC** (`Regular` & `Bold`, Subset OTF, ~11 MB total) on Ubuntu GitHub Actions runners without `apt-get update` or `fonts-noto-cjk`.

## Usage

```yaml
- name: Install Traditional Chinese Fonts
  uses: hddio5421/cjk-fonts@v1
```

Optional input if a tool relies on `fontconfig` cache (`fc-cache -f`):

```yaml
- name: Install Traditional Chinese Fonts
  uses: hddio5421/cjk-fonts@v1
  with:
    refresh-cache: 'true'
```

## Installed Paths

- `/usr/share/fonts/opentype/noto/NotoSansTC-Regular.otf`
- `/usr/share/fonts/opentype/noto/NotoSansTC-Bold.otf`
- `/usr/share/fonts/opentype/noto/NotoSansCJKtc-Regular.otf` (symlink)
- `/usr/share/fonts/opentype/noto/NotoSansCJKtc-Bold.otf` (symlink)
- `/usr/share/fonts/truetype/noto/NotoSansTC-Regular.otf` (symlink)
- `/usr/share/fonts/truetype/noto/NotoSansTC-Bold.otf` (symlink)

## License

The bundled Noto Sans TC font files are licensed under the **SIL Open Font License 1.1** (see [LICENSE](LICENSE)).
