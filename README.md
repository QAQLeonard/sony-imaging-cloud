# 索尼云创 · Sony Imaging Cloud

用手机浏览和管理创意外观、快门声音，在已安装配套固件的 Sony A7C II（ILCE-7CM2）上更新素材。

[索尼云创网站](https://sony.leonardsaikou.top/) · [下载 v1.01](https://github.com/QAQLeonard/sony-imaging-cloud/releases/tag/v1.01) · [A7C2Tools 电脑端](https://github.com/QAQLeonard/a7c2-tools) · [使用说明](USER_GUIDE.zh-CN.md) · [更新日志](CHANGELOG.zh-CN.md)

## 下载 1.01

| 平台 | 安装包 | 安装说明 |
| --- | --- | --- |
| Android 10 及以上 | [下载 APK](https://github.com/QAQLeonard/sony-imaging-cloud/releases/download/v1.01/SonyImagingCloud-Android-1.01.apk) | 沿用项目原签名，已验证从 1.00 覆盖安装。安装过其他签名的版本时，请先导出素材并备份草稿。 |
| iOS 17 及以上 | [下载 IPA](https://github.com/QAQLeonard/sony-imaging-cloud/releases/download/v1.01/SonyImagingCloud-iOS-1.01-selfsign.ipa) | 安装前需要自行签名。系统版本号为 1.0.1，构建号 101。 |

[核对 SHA-256](https://github.com/QAQLeonard/sony-imaging-cloud/releases/download/v1.01/SHA256SUMS.txt)

## 从素材库开始

- **自定义图标**　在素材库打开外观，点“写入相机”，输入 1–4 个字符即可查看两种尺寸的菜单图标。比如将图标设为 `NC18`，机内名称仍可叫“街拍”，拍摄时记录的照片 ID 仍为 `T018`。
- **批量分配**　选择“批量写入外观”，将同一款外观填入多个槽位，或按顺序分配多款外观。每个槽位都能单独调整名称和图标。确认前请检查清单。
- **发现和照片社区**　按品牌、风格和格式筛选素材。照片社区在同一款 App 内，可编辑白平衡、保存本机草稿和预览。线上浏览与发布照片需要另外配置照片服务。

## 连接相机前

首次安装配套固件请使用 [A7C2Tools 电脑端](https://github.com/QAQLeonard/a7c2-tools/blob/main/README.zh-CN.md)。仅安装 App 不会改变机身固件或增加可用槽位。1.01 会读取机身实际开放的 6、12 或 18 槽。批量写入遇到错误即停止，已完成的槽位保留。连接中断或结果不明时，先查看上次写入记录并核对机身状态，避免重复写入。

本版已完成自动化测试和模拟器检查。实体手机连接、写入及机内显示仍需实机验收。首次安装或修改机身存在风险，请先阅读电脑端的风险说明并备份重要数据。

## 开发与许可

本仓库维护[使用文档](USER_GUIDE.zh-CN.md)与[机型接入说明](INTEGRATION.zh-CN.md)。客户端及机内组件闭源，安装包在 [Releases](https://github.com/QAQLeonard/sony-imaging-cloud/releases) 提供。其他机型需单独适配与联调。

本仓库原创文档与接口示例沿用 [PolyForm Noncommercial License 1.0.0](LICENSE)。第三方组件保留各自许可。
