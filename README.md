# mkcert for TerraMaster TOS

使用 `mkcert` 为本地开发环境生成 HTTPS 证书。上游开发者为 The mkcert Authors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-mkcert/releases)

将证书和私钥写入自己的工作目录。示例使用专用 CA 目录，并为保留测试域名 `nas.example.test` 签发证书。

```sh
umask 077
mkdir -p dev-ca
CAROOT="$PWD/dev-ca" mkcert -cert-file nas.pem -key-file nas-key.pem nas.example.test
```

## 隐私与来源

命令在本地生成 CA 材料及站点证书。用户主动执行 `mkcert -install` 时会把对应的 CA 证书加入本机信任库。请妥善保管 CA 私钥和站点私钥。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/FiloSottile/mkcert) · [二进制发行](https://github.com/FiloSottile/mkcert/releases/tag/v1.4.4)
