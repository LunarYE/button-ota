# Button OTA

Button ESP32-S3 Zero 的公开签名固件发布仓库。

- 发布基址：`https://ota.lunareclipse.cn/button/ota/s3-zero`
- 发布分支：`main`
- 仓库账号：`LunarYE`
- DNS：`ota.lunareclipse.cn` 通过 CNAME 指向 `lunarye.github.io`
- 设备操作：手动检查、下载并校验，最后由用户确认重启

## 当前版本

- 固件版本：1.0.7（整数版本号 `1000007`）
- 固件文件：`clicker-1000007.bin`
- 固件 SHA-256：`fbf2d0b924dcc6ca1eabe22f5a7d69fbbef31cbbf2359d6aaf5732a60faa757d`
- 清单文件：`manifest.json`

设备会验证 RSA-PSS 签名、固件摘要、型号和版本。发布目录只包含公开固件与签名清单，签名私钥和设备配置不得提交到此仓库。

`.gitattributes` 禁止 Git 归一化清单换行，确保线上清单与原始发布包逐字节一致。
