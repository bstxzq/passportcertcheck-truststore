# PassportCertCheck 离线信任库

「护照证书检查」iOS App 手动更新信任库时使用的静态托管目录，由 GitHub Pages 提供 HTTPS 访问。

- `manifest.json` / `manifest.sig`：清单与 Ed25519 签名，App 内置公钥验签
- `csca_truststore.pack`：CSCA 信任库（BSI Master List 快照）
- `chn_crl.der`：ICAO 中国 CRL 快照
- `weak_certs.json` / `weak_primes.json`：已知弱密钥证书与弱素数清单
- `truststore_meta.json`：版本与元数据

`index.html` 是给用户和审核员看的信任库说明页（版本、数据来源、文件清单与校验值、App 内更新步骤），页面运行时只读取同目录的 `truststore_meta.json` 与 `manifest.json` 展示最新信息，不加载任何第三方资源。

App 默认完全离线，仅在用户于设置中显式开启「允许联网更新信任库」并点击「立即更新」时访问本目录。
