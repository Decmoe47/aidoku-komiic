# Komiic for Aidoku

独立的 Komiic 图源，适用于 Aidoku 0.7.1 及以上版本。

## 安装与更新

在 Aidoku 的「设置 → 图源列表」添加以下地址。

```text
https://raw.githubusercontent.com/Decmoe47/aidoku-komiic/gh-pages/index.min.json
```

[订阅文件及安装包所在分支](https://github.com/Decmoe47/aidoku-komiic/tree/gh-pages) · [备用订阅地址](https://decmoe47.github.io/aidoku-komiic/index.min.json) · [下载 v5 安装包](https://decmoe47.github.io/aidoku-komiic/sources/zh.komiic-v5.aix)

v5 延用 `zh.komiic` 和原始漫画、章节 ID。从 v3 或 v4 更新时，请保留现有图源和书架数据，添加此列表后在 Aidoku 中检查更新。

在 Komiic 图源设置里可以切换 `komiic.cc`（默认）和 `komiic.com`，也可以使用 Komiic 邮箱和密码登录或登出。已有 Cookie 设置无需迁移。站点网页仍由 Aidoku 的内嵌浏览器打开，浏览器使用它自己的网站会话。

首页沿用社区版的本月最热、总排行和最近更新布局。章节日期优先显示 Komiic 的更新时间，其次使用创建时间。

## 构建

GitHub Actions 在 `main` 更新时编译 WASM，生成 `.aix` 和图源列表，再发布到 GitHub Pages 和仓库的 `gh-pages` 分支。本地可以使用相同版本的 Aidoku CLI 构建。

```sh
rustup target add wasm32-unknown-unknown
cargo install --locked --git https://github.com/Aidoku/aidoku-rs.git --rev ae6485e3c14ecd1fd5497d170eae884c68d04a87 aidoku-cli
aidoku package
aidoku verify package.aix
aidoku build package.aix --name "Komiic 漫画"
```

## 来源

- 漫画、章节和网页路径沿用 [suiyuran/aidoku-zh-sources 的 Komiic 源](https://github.com/suiyuran/aidoku-zh-sources/tree/76b9d762be73d3713de8e29e4c6242eee2e391da/src/rust/zh.komiic)，经授权发布。
- 邮箱登录、Bearer Token 和登出逻辑取自 [Aidoku-Community/sources 的 Komiic 源](https://github.com/Aidoku-Community/sources/tree/e05c8c949c6adc7a13423f060d13aafd317ca0b1/sources/zh.komiic)。随附的 MIT 与 Apache-2.0 许可文本适用于取自 Aidoku-Community 的代码。
