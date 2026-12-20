# ZCode Personal 模型配置

[在线清单](https://xiaobaoaaaaaa.github.io/zcode-models/manifest.json) · [模型规则](model-feed.json) · [审核与发布](https://github.com/xiaobaoaaaaaa/zcode-models/actions/workflows/model-feed.yml)

ZCode Personal 从 4.2.0-personal.3 起默认使用本仓库的签名模型配置。客户端预置验签公钥和离线基线。个人设置优先，已运行的请求保持原有配置。

## 维护

1. 默认分支每日 03:23 UTC 通过 discover 核对上游版本、models.dev 与 OpenRouter。下载工作流中的 model-changes 报告，核对厂商文档和具体协议。
2. 修改 `model-feed.json`，将 revision 提升到高于上游和线上版本的新整数。确认变更仅涉及预期型号。不要放入任何凭据。
3. 手动运行 Model feed，选择 publish。工作流从固定提交的 [ZCode 源码](https://github.com/xiaobaoaaaaaa/ZCode/tree/4d0c01ca5428eab5f2f202181609a4d703fb3bae) 读取正式基线和校验工具，使用本仓库规则合并、测试、签名并部署到 Pages。定时任务不会发布。
4. 验证在线清单与新建请求。恢复旧行为请使用更高版本重新发布。更新上游基线和工具时，在工作流中明确更换审核过的提交，并同步此链接。

签名私钥仅用于发布。客户端只使用内置公钥。工作流通过仓库变量 `ZCODE_MODEL_MANIFEST_URL` 读取当前线上版本，防止重发或降级。
