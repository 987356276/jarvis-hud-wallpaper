# J.A.R.V.I.S. HUD 动态壁纸

钢铁侠风格的 Windows 双界面动态壁纸，基于 [Lively Wallpaper](https://github.com/rocksdanister/lively)（免费开源）。
单文件 HTML，图片 / 字体 / 音频全部 base64 内嵌，无任何外部依赖与网络请求（可选的 DeepSeek 对话除外）。

## 两个界面

- **主控台（HUD）**：钢铁侠线稿底图 ＋ 实时时钟 / 网络速率 ＋ 反应堆呼吸光晕 / 眼部辉光 / 装甲电路流光 ＋ 点击反应堆进入 Jarvis
- **Jarvis 智脑屏**：粒子巨环 ＋ 鼠标交互光尘 ＋ 聊天对话（内置离线应答；填入 DeepSeek API Key 后实时联网回答）＋ 御姐音语音回应
- **金属舷窗文件停泊区**（两屏右侧同位）：拉丝金属厚框 ＋ 外投影凸起 ＋ 斜面倒角 ＋ 玻璃内阴影 ＋ 静态斜向反光 ＋ 8 颗铆钉；
  框内深色不透明底 ＋ 漂移光尘 ＋ 扫描光带 ＋ HUD 蚀刻刻度，专为摆放桌面图标 / 快捷方式设计，图标文字清晰不受干扰

## 安装

1. 安装 [Lively Wallpaper](https://github.com/rocksdanister/lively/releases)（v2.0+）
2. 把本仓库三个文件放在同一文件夹：`Jarvis壁纸.html`、`LivelyInfo.json`、`LivelyProperties.json`
3. 打开 Lively → 添加壁纸 → 选择 `Jarvis壁纸.html` → 设为桌面壁纸
4. 右键 Lively 托盘图标 → 自定义壁纸属性：可调辉光强度、环境音、填入 DeepSeek API Key（可选）

> 建议 16:9 显示器（画布 1920×1080 自适应缩放）。双显示器可分别设置。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `Jarvis壁纸.html` | 壁纸本体（单文件，约 8.5 MB，含内嵌资源） |
| `LivelyInfo.json` | Lively 壁纸元信息 |
| `LivelyProperties.json` | 属性面板定义（辉光 / 环境音 / API Key） |

## 隐私说明

- 壁纸本身不发起任何网络请求；仅在填入 DeepSeek API Key 后，聊天内容会发送到 DeepSeek 官方接口
- API Key 只保存在本机浏览器 localStorage，不会上传到任何第三方
- 仓库不包含任何个人密钥、路径或隐私数据

## 致谢与声明

- 字体：[JetBrains Mono](https://github.com/JetBrains/JetBrainsMono)（OFL-1.1）、[更纱黑体 Sarasa Gothic](https://github.com/be5invis/Sarasa-Gothic)（OFL-1.1），已按字符子集内嵌
- 本项目为粉丝创作，与 Marvel / Disney 无关联；"钢铁侠 / Iron Man / J.A.R.V.I.S." 相关形象与名称权利归原权利方所有，请勿用于商业用途

## License

[MIT](LICENSE)
