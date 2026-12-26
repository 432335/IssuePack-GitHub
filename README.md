# 图标占位说明

当前版本没有二进制图标，`manifest.json` 不声明 `icons` 或 `action.default_icon`，浏览器会使用默认扩展图标。无需添加图片即可加载。

如需自定义图标，在本目录放入透明背景的正方形 PNG 文件：`icon-16.png`、`icon-32.png`、`icon-48.png` 和 `icon-128.png`，尺寸与文件名一致。

在 `manifest.json` 根对象中添加以下字段，并保留其他配置及原有的 `default_title`：

```json
{
  "icons": {
    "16": "icons/icon-16.png",
    "32": "icons/icon-32.png",
    "48": "icons/icon-48.png",
    "128": "icons/icon-128.png"
  },
  "action": {
    "default_title": "打包为 AI 上下文",
    "default_icon": {
      "16": "icons/icon-16.png",
      "32": "icons/icon-32.png"
    }
  }
}
```

路径相对于扩展根目录。确认文件存在后，在扩展管理页重新加载扩展。
