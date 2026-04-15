# Telegram Check-in Skill

使用 `agent-browser` 对 Telegram Web 上的机器人进行自动签到。

## 功能

- 🤖 自动点击内联键盘按钮完成签到
- 🍪 持久化 Chrome Profile 保存 cookies，关掉再开无需重新扫码登录
- ✅ 自动验证签到结果

## 前置条件

### 1. 安装 agent-browser

```bash
npm install -g agent-browser
# 或
brew install agent-browser
# 或
cargo install agent-browser
```

首次使用需要安装 Chrome：
```bash
agent-browser install
```

### 2. 创建 Chrome Profile

```bash
# 创建专用 profile 目录
mkdir -p ~/.chrome-profiles

# 首次运行，手动扫码登录 Telegram
agent-browser --profile ~/.chrome-profiles/telegram-web open https://web.telegram.org
# ... 扫码登录 ...

# 之后运行自动签到
agent-browser --profile ~/.chrome-profiles/telegram-web open https://web.telegram.org
# session 会自动恢复，无需重新登录
```

### 3. 安装 Skill

将此 skill 放到你的 OpenClaw skills 目录：
```bash
cp -r telegram-checkin ~/.openclaw/skills/
```

## 使用方法

### 自动签到流程

```bash
# 打开 Telegram Web
agent-browser --profile ~/.chrome-profiles/telegram-web open https://web.telegram.org

# 等待页面加载
agent-browser --profile ~/.chrome-profiles/telegram-web wait --load networkidle

# 获取页面元素
agent-browser --profile ~/.chrome-profiles/telegram-web snapshot

# 点击机器人入口（在 snapshot 中找到对应元素）
agent-browser --profile ~/.chrome-profiles/telegram-web click <元素引用>

# 等待机器人消息加载
agent-browser --profile ~/.chrome-profiles/telegram-web wait --load networkidle

# 点击签到按钮
agent-browser --profile ~/.chrome-profiles/telegram-web snapshot
agent-browser --profile ~/.chrome-profiles/telegram-web click <签到按钮引用>
```

## 配合 OpenClaw 使用

在 OpenClaw 中安装此 skill：
```bash
clawhub install telegram-checkin
```

## 注意事项

- **必须使用 `--profile` 而不是 `--session-name`**：`--session-name` 无法保存 httpOnly cookies，Telegram 使用的是 httpOnly cookies
- **Profile 必须指定为绝对路径**：`~/.chrome-profiles/telegram-web`
- **不要在签到浏览器中登录其他账号**：保持 profile 专用

## License

MIT
