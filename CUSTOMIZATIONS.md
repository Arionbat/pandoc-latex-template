# 定制与上游更新

`master` 跟随上游，`custom` 保留本 fork 的定制。普通 PDF 模板支持在 Markdown 的 YAML 元数据中设置左侧页眉 Logo：

```yaml
header-left-logo: path/to/logo.png
```

省略该字段时，左侧页眉显示 `header-left` 或文档标题。

新克隆需要添加上游远程仓库：

```sh
git remote add upstream https://github.com/Wandmalfarbe/pandoc-latex-template.git
```

上游发布后，将新版本标签合入 `custom`。下面以 `v3.5.1` 为例，在仓库根目录执行：

```sh
git fetch upstream --tags
git switch custom
git pull --ff-only
git merge v3.5.1
bash tools/release.sh 3.5.1-custom
```

用 `dist/eisvogel.latex` 试导出有 Logo 和无 Logo 的文档，并用 `dist/eisvogel.beamer` 试导出幻灯片。验证后运行 `git push origin custom`。在 GitHub 的 `master` 分支使用 **Sync fork** 即可单独同步上游默认分支。
