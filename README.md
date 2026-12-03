# mservice

只保留容器构建流程，源码在本地维护。

镜像：`ghcr.io/<owner>/<repo>:latest`、`:allinone`

发版：把源码推到 `main`，在 Actions 手动运行 `build`（或推 `v*` 标签）。构建与自检通过后，源码会被自动移除。
