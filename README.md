# termius-deb (Arch Linux)

将 Termius 官方 `.deb` 重新打包为 Arch Linux 包（仅解包负载，不执行 Debian 维护脚本）。

## 构建与安装

```bash
makepkg -si
# 或手动安装：
makepkg -s
sudo pacman -U termius-deb-10.4.1-1-x86_64.pkg.tar.zst
```

`PKGBUILD` 从带版本号的 pool URL 下载官方 deb（`deb.termius.com/pool/main/t/termius-app/termius-app_${pkgver}_amd64.deb`），并通过 `sha256sums` 校验完整性。
