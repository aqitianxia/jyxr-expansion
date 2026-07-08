# 金庸群侠传XR 扩展内容

这是基于 `jyxr-base` 复制出来的完整扩展 MOD，用于新增剧情、地图事件、角色、物品和其他自定义内容。

## 使用方式

把本仓库放到 Godot 工程的 `mods/jyxr-expansion` 目录下：

```text
jyxr-web-editor/
  mods/
    jyxr-expansion/
      mod.json
      data/
      poster.jpg
```

然后通过项目内的 MOD launcher 或 `tools/JsonEditor` 选择“金庸群侠传XR 扩展内容”。

## 编辑约定

- 优先修改 `data/` 下的 JSON 和 story 文件。
- 不直接修改 `jyxr-base`，基础内容只作为来源参考。
- `poster.jpg` 作为 launcher 展示图保留在仓库中。
- Godot 生成的 `*.import`、本地存档、编辑器备份和缓存文件不提交。
