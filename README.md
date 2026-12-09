# SONY IMAGING CLOUD · 索尼云创

索尼云创 Android／iOS 客户端的使用与机型接入文档。

**iOS 最新预览版：0.3.0-preview；Android：0.2.0-preview（2026-12-09）**

- [下载安装包](https://github.com/QAQLeonard/sony-imaging-cloud/releases)：Android APK 和供自行签名的 iOS IPA。
- [更新说明](CHANGELOG.zh-CN.md)：iOS 原生登录、照片与素材扩展、验证范围及历史版本。
- [使用说明](USER_GUIDE.zh-CN.md)：社区、本地素材、连接相机和安装。
- [机型接入文档](INTEGRATION.zh-CN.md)：固定命令、机内适配、能力字段和联调。
- 社区网站：[sony.leonardsaikou.top](https://sony.leonardsaikou.top/)。

| 平台 | 系统要求 | 当前发行 |
| --- | --- | --- |
| Android | Android 10+ | 恢复苹果风格配色，整合开发者 ui.10 的筛选、推荐、胶卷列表、素材管理和照片草稿扩展 |
| iOS | iOS 17+ | 0.3.0：原生登录、照片草稿／服务接入、筛选／推荐／胶卷列表、素材批量管理／回收站／ZIP 和主题设置；安装前需自行签名 |

两端照片社区的线上服务仍需独立部署；未配置时可使用本机草稿、参数编辑和预览。iOS 新增功能和安装步骤见 [iOS 0.3 使用补充](USER_GUIDE.ios-0.3.zh-CN.md)。

Android APK 沿用原项目预览签名；开发者的重签 ui.10 包使用不同证书，不能直接覆盖，请先保存素材和草稿。iOS IPA 是待用户签名包，不是点开即装的已签名版本。

本轮通过 Android 编译、41 项单元测试、611 项增量规则检查、Lint 无错误及 Android 15 模拟器页面检查；iOS 0.3 的 30 项 Core 测试、iPhoneOS Release 编译和模拟器交互结果见新版更新说明。真实手机、相机配对／热点、写入与效果仍需分别验收。

首次机身授信和固件安装沿用电脑端流程。当前客户端面向 A7C II／ILCE-7CM2，其他机型须完成适配与联调。

客户端和机内组件保持闭源；公开 Git 仓库仅维护文档，安装包放在 Releases。iOS 源码仅在经用户批准的私有仓库构建分支中编译。原厂固件、备份、证书、私钥和访问凭证不公开。

本仓库原创文档与接口示例沿用 **PolyForm Noncommercial License 1.0.0**，完整条款见 [LICENSE](LICENSE)。第三方组件保留各自许可。
