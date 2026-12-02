# Haste × The Boys 角色模组 · 展示站（theboys-site）

《Haste》（Steam 游戏，appid 1796470）的**非官方粉丝模组展示页**：通过创意工坊的
AethaModelSwap 框架，把《黑袍纠察队》的祖国人（Homelander）与火车头（A-Train）
两套模型替换进游戏主角外观。纯静态站点——无构建步骤、无外部依赖、无任何脚本统计。

- **在线地址**：<https://theboys.vocabfan.online/>
- （GitHub Pages 原始地址：<https://yangfanwudi.github.io/theboys-site/>，301 跳转到自定义域名）
- **反馈**：[GitHub Issues](https://github.com/yangfanwudi/theboys-site/issues) 或站点内[反馈页](https://theboys.vocabfan.online/feedback.html)

## 截图

| 桌面端（1440×900） | 移动端（390×844） |
| --- | --- |
| ![首页桌面端截图](docs/screenshots/home-desktop.png) | ![首页移动端截图](docs/screenshots/home-mobile.png) |

![关于页桌面端截图](docs/screenshots/about-desktop.png)

> 截图为真实浏览器渲染（`docs/screenshots/`），如站点改版请重新截取替换。

## 页面清单

| 页面 | 说明 |
| --- | --- |
| `index.html` | 首页：角色预览、前置依赖 AethaModelSwap（创意工坊 ID 3508742571）、四步安装指南、当前进度、技术细节、致谢与免责声明 |
| `about.html` | 关于本站 |
| `privacy.html` | 隐私政策 |
| `feedback.html` | 反馈与建议（邮箱 / GitHub Issues） |

全部页面为中英双语（`data-lang` 切换，右上角 EN / 中文 按钮，偏好保存在浏览器 localStorage）。

## 本地运行

无需安装任何依赖，二选一：

```bash
# 方式一：直接双击 index.html（离线可用）

# 方式二：起一个静态服务器
python -m http.server 8137 --directory .
# 或
npx serve .
```

然后访问 `http://127.0.0.1:8137/`。

## 目录结构

```
theboys-site/
├── index.html          # 首页
├── about.html          # 关于
├── privacy.html        # 隐私政策
├── feedback.html       # 反馈
├── css/style.css       # 首页样式（其余页面为页内样式）
├── js/main.js          # 语言切换、吸顶边框（原生 JS，44 行）
├── assets/             # 256×256 游戏内图标 ×2 + og-cover.jpg 封面
├── docs/screenshots/   # README 截图
├── robots.txt / sitemap.xml / CNAME
└── README.md
```

## 部署

GitHub Pages 仓库 `yangfanwudi/theboys-site`（push 即部署），自定义域名
`theboys.vocabfan.online` 由根目录 `CNAME` 文件声明。sitemap 与 canonical
均指向自定义域名。

## 边界与限制

- **非官方粉丝作品**：与 Amazon、MGM、DC、Warner Bros.、Landfall 及原模型作者
  无任何关联、未获授权；相关角色 IP 归 Amazon、Dynamite 等权利人所有，权利人
  提出要求时会及时移除相关内容。
- **不提供模组文件**：本站只是展示页，不托管、不分发任何 `.hastemodel` 或其他
  模组文件；安装方式即 Steam 创意工坊订阅（框架 AethaModelSwap + 本包）。
- **不接广告**：本站永不接入 Google AdSense 或任何广告、联盟推广，也没有访问
  统计与追踪脚本；仓库中不存在 `ads.txt`。隐私政策页有相同承诺。
- **第一版仅支持 Windows**、仅替换模型；语音替换在后续计划中。
- 资源包必须用与游戏相同的 Unity 6000.2.13f1 构建，旧版本构建的包无法加载。
- 站点本身为纯静态展示页，双击即可离线打开；除 GitHub Pages 托管平台日志外无
  额外数据收集。

## 素材与许可

- **祖国人模型**：Sketchfab 作者 [StarRosea](https://sketchfab.com/3d-models/none-164adb642f0040678bc78988c7b59df1)（基于 ShadowGear），CC-BY 授权。
- **火车头模型**：Sketchfab 作者 [Fortnite Meow Skulls](https://sketchfab.com/3d-models/none-7c84803cf68d42eea5088314882d4992)（原作者 @carinhaqualquer），CC-BY 授权。
- **加载框架**：AethaModelSwap，独立创意工坊项目（ID 3508742571），未随本包分发。
- CC-BY 许可只覆盖模型作者自己的贡献，不授予角色 IP 的任何权利。站点代码与
  文案未附单独许可协议。
