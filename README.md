# Mcoo 服务端日志分析工具

一个纯前端的 Minecraft 服务端日志分析工具，帮助服务器管理员快速统计玩家数据、聊天记录、死亡信息以及村民死亡数据。

![预览图](preview.png)

## 功能特性

- **玩家统计**：分析真玩家和假玩家的在线时长、聊天消息数、死亡次数、注册时间和最后上线时间
- **玩家合并**：支持将改名前后的玩家识别为同一人
- **玩家剔除**：支持排除特定玩家不参与统计
- **村民分析**：按职业分类统计村民死亡数据
- **Excel 导出**：支持将分析结果导出为 Excel 文件
- **压缩包支持**：支持解析 zip 压缩包，可包含多层嵌套的 .log 和 .log.gz 文件
- **深色/浅色模式**：一键切换主题
- **响应式设计**：适配不同屏幕尺寸

## 使用方法

1. 打开 `McooLogAnalysisTool.html` 文件（建议使用浏览器打开）
2. 点击或拖拽上传日志压缩包（支持 zip 格式）
3. 可选：配置剔除玩家和合并玩家名单
4. 点击「开始分析」按钮
5. 查看分析结果，支持按表头排序
6. 点击「下载 Excel」按钮导出数据

## 配置说明

### 合并玩家

**作用**：将改名前后的玩家识别为同一人，使用最新ID显示。

**输入格式**：
```
[玩家ID1,玩家ID2],[玩家ID3,玩家ID4]
```

**示例**：
```
[10_01Amazing,Beijixiong_QWQ],[OldName,NewName]
```

**说明**：
- 使用英文方括号 `[]` 包裹每组需要合并的玩家
- 每组内的玩家使用英文逗号 `,` 分隔
- 不同组之间使用英文逗号 `,` 分隔
- 系统会自动将同组内的所有玩家数据合并，显示最新ID

### 剔除假玩家

**作用**：将指定玩家识别为假玩家，不参与真玩家统计。

**输入格式**：
```
假玩家ID1,假玩家ID2,假玩家ID3
```

**选项**：
- **使用默认配置**（默认勾选）：自动使用内置的假玩家列表，包含 `awa, Notch, Herobrine, QwQ, Slime, Alex, shunfeng, Alex1, Sleep, SandsJ, bot-32x, 32x, Qyb, qianyinbei, Stone, Pig, shunfung, Bee, Beijixiong_QWQ, RL`
- **自定义配置**：取消勾选后，在下方输入框中自定义假玩家列表

**示例**（自定义模式）：
```
MyBot,TestBot,FakePlayer1,FakePlayer2
```

**说明**：
- 自动识别以 `bot` 开头的玩家为假玩家
- 自定义列表中的玩家ID不区分大小写

## 日志格式支持

### 真玩家/假玩家登录
```
[15:48:00] [Server thread/INFO]: com.mojang.authlib.GameProfile@123456789[id=PlayerName...
```

### 玩家聊天
```
[15:48:00] [Server thread/INFO]: <PlayerName> Hello World
```

### 玩家死亡
```
[15:48:00] [Server thread/INFO]: PlayerName was slain by Zombie using sword
```

### 村民死亡
```
[15:48:00] [Server thread/INFO]: Villager class_1646['Farmer'/9071886... died...
```

## 技术栈

- HTML5 + CSS3 + Vanilla JavaScript
- [JSZip](https://stuk.github.io/jszip/) - ZIP 文件解析
- [pako](https://nodeca.github.io/pako/) - Gzip 解压
- [SheetJS](https://sheetjs.com/) - Excel 文件生成

## 部署

本项目为纯前端应用，可直接部署到：

- GitHub Pages
- Vercel
- Netlify
- 任意静态网页托管服务

## 许可证

本项目采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh) 许可证。

**您可以自由地：**
- 下载并使用本项目
- 复制、分发和传播本项目
- 修改本项目

**但必须遵守以下条件：**
- **署名**：您必须给出适当的署名，提供许可证的链接，并标明是否进行了修改
- **非商业性使用**：您不得将本项目用于商业目的

## 贡献者

Designed by [DoubleSpirit121](https://github.com/GeminiAlpha-1)
