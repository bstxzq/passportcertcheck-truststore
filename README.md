# PassportCertCheck 离线信任库

「护照证书检查」iOS App 手动更新信任库时使用的静态托管目录，由 GitHub Pages 提供 HTTPS 访问。

- `manifest.json` / `manifest.sig`：清单与 Ed25519 签名，App 内置公钥验签
- `csca_truststore.pack`：CSCA 信任库（BSI Master List 快照）
- `chn_crl.der`：ICAO 中国 CRL 快照
- `weak_certs.json` / `weak_primes.json`：已知弱密钥证书与弱素数清单
- `truststore_meta.json`：版本与元数据

App 默认完全离线，仅在用户于设置中显式开启「允许联网更新信任库」并点击「立即更新」时访问本目录。
