# 在 macOS 上关掉 Chrome 的 AI Mode

点一下地址栏就弹出一个 "Ask anything"，很烦。

环境：macOS 15，Chrome 159.0.8154.110。

## 已经没用的方法

网上的教程大多是这两种：

- 右键地址栏，取消勾选 `Always show Google AI Mode shortcut`：我这里没有这个选项。
- 禁用 `chrome://flags/#ai-mode-omnibox-entry-point`：Chrome 159 里已经搜不到这个 flag 了。

## 用策略关

Chrome 有一套给企业管理员用的策略，其中 `AIModeSettings` 设为 `1` 就是禁用 AI Mode。macOS 上可以用描述文件下发，个人电脑也能装。

在终端里生成描述文件：

```bash
cat > disable-chrome-ai-mode.mobileconfig <<EOF
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>PayloadContent</key>
	<array>
		<dict>
			<key>PayloadType</key>
			<string>com.google.Chrome</string>
			<key>PayloadIdentifier</key>
			<string>local.chrome.disable-ai-mode.settings</string>
			<key>PayloadUUID</key>
			<string>$(uuidgen)</string>
			<key>PayloadVersion</key>
			<integer>1</integer>
			<key>AIModeSettings</key>
			<integer>1</integer>
		</dict>
	</array>
	<key>PayloadDisplayName</key>
	<string>Disable Chrome AI Mode</string>
	<key>PayloadIdentifier</key>
	<string>local.chrome.disable-ai-mode</string>
	<key>PayloadScope</key>
	<string>System</string>
	<key>PayloadType</key>
	<string>Configuration</string>
	<key>PayloadUUID</key>
	<string>$(uuidgen)</string>
	<key>PayloadVersion</key>
	<integer>1</integer>
</dict>
</plist>
EOF
```

然后安装：

1. 双击 `disable-chrome-ai-mode.mobileconfig`。
2. 打开 **系统设置 → 通用 → 设备管理**，双击 **Disable Chrome AI Mode**，点 **安装**。文件是自己生成的，所以会提示未签名。
3. `⌘Q` 完全退出 Chrome，再重新打开。

打开 `chrome://policy`，能看到 `AIModeSettings` 的值是 `1` 就说明策略生效了。

装完以后 Chrome 菜单里会显示“由贵单位管理”，这是用了策略之后的正常提示。想恢复的话，在“设备管理”里删掉这个描述文件，再重启 Chrome。

## 为什么不用 `defaults write`

网上也有人直接写用户偏好：

```bash
defaults write com.google.Chrome AIModeSettings -int 1
```

我没有试这个。Chrome 自带的策略清单里，`AIModeSettings` 的 `pfm_targets` 只有 `user-managed`，看起来只接受受管配置，所以直接用了描述文件。

以后 Chrome 更新了，可以用这条命令看看策略还在不在：

```bash
grep -A 10 "AIModeSettings" "/Applications/Google Chrome.app/Contents/Resources/com.google.Chrome.manifest/Contents/Resources/com.google.Chrome.manifest"
```

## References

- [Chrome Enterprise release notes](https://support.google.com/chrome/a/answer/7679408)
- [Disable Chrome's AI features with a macOS config profile](https://caillou.ch/blog/2026-06-26-disable-chrome-ai-omnibox/)
