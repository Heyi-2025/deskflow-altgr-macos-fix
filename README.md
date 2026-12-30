# Deskflow 右 Alt 失效修复 · Windows Right Alt to macOS Right Option

[中文](#中文) · [English](#english) · [Deskflow 1.27.0 source](#references)

**在 Windows 服务端为 Mac 客户端设置 `modifierAltGr=alt`。**

**On the Windows server, set `modifierAltGr=alt` for the Mac client.**

```text
recv key down id=0x0000ef7e, mask=0x2004, button=0x0138
key ef7e is not on keyboard
```

这两行同时出现，说明按键已经到达 Mac，Deskflow 在转换键位时遇到了问题。

These two lines together mean the Mac received the key but Deskflow couldn't map it to a local key.

## 中文

### 鼠标能跨屏，绑定语音输入的侧键却没反应

实测环境为 **Deskflow 1.27.0，Windows 便携版服务端 → macOS 客户端**。鼠标直连 Mac 时，侧键可以用右 Option（⌥）唤起豆包语音输入。接到 Windows 后，移动、点击和另一个绑定 Win + Tab 的侧键都正常，只有语音侧键失效。换了两个品牌的鼠标都能复现。

如果你用的是键盘右 Alt，或其他依赖右 Option 的快捷键，也可以先核对上面的报错。这条路径下，Windows 将右 Alt 发送为 AltGr（`0xEF7E`）。把 AltGr 映射为 Alt 后，Deskflow 会保留右侧键位，Mac 就能收到右 Option。左 Alt 的映射保持原样。

### 实测修复方法

1. 在 Windows 的 Deskflow 窗口中记下已连接的 **Mac 客户端名称**。下文用 `ExampleMac` 举例。
2. 从系统托盘退出 Windows 端 Deskflow。找到 `deskflow.exe` 所在目录，备份其中的 `settings\Deskflow.conf`。
3. 用文本编辑器打开这份配置文件，找到对应的 `[computer_ExampleMac]` 段。保留原有内容，只添加或更新 `modifierAltGr=alt` 这一行。已有这个键时直接改值，避免重复。
4. 保存并重新启动 Windows 端 Deskflow。等 Mac 重新连接后测试。

```ini
[computer_ExampleMac]
name=ExampleMac
modifierAltGr=alt
```

**如果 Computers 是灰色的**，请看 Advanced 里的 **Use a server config file**。勾选后，Computers 和 Hotkeys 会被禁用。保留原勾选与外部文件路径即可。1.27.0 会跳过外部 `deskflow-server.conf` 中的 `section: screens`，每台电脑的修饰键映射从主设置读取。

**如果没有这份文件**，先查看 Windows 端启动日志中的 `initial settings file`。安装版可能使用注册表。如果 Computers 可用，可在 **Configure Server → Computers** 双击 Mac，在 **Modifier Keys** 中把 **Alt Gr** 设为 **Alt**。这次实测采用的是便携版文件方式。

### 验证与撤销

- 光标移到 Mac 的输入框里，按下再松开侧键。实测 macOS 收到了 **右 Option，键码 61**，豆包语音输入恢复。按住说话的用户还可检查松手能否结束。
- 需要看日志时，在 Mac 端 **Preferences → Logs** 临时选择 **Verbose**。原始记录仍可能显示 `recv key down id=0x0000ef7e`。接着查找 `key down translated to id=0x0000efea`。如果连对应的接收记录都没有，先查 Windows 鼠标按键绑定和跨屏连接。
- 详细日志可能包含其他按键。测试期间避免输入敏感信息，结束后恢复原日志级别。
- 此设置会影响发往这台 Mac 的所有 AltGr 输入。如果需要用 AltGr 输入特殊字符，请一并测试。要撤销，退出 Windows 端 Deskflow，恢复原值或删除新增行，再启动。

## English

### Mouse side button or Right Alt stops working on the Mac

Tested with **Deskflow 1.27.0 on both ends, Windows portable server → macOS client**. A mouse button bound to Right Alt triggered Doubao voice input when the mouse was connected directly to the Mac. Through Deskflow, pointer movement, clicks and a second button bound to Win + Tab still worked. The voice button failed on two different mouse brands.

The same diagnostic applies to a physical Right Alt key if you see both log lines above. In this case, Windows sends Right Alt as AltGr (`0xEF7E`). Mapping AltGr to Alt preserves the right-hand side, so macOS receives Right Option. Left Alt keeps its existing mapping.

### Fix on the Windows server

1. Note the **Mac client's name** in Deskflow. This example uses `ExampleMac`.
2. Quit Deskflow from the Windows system tray. Back up `settings\Deskflow.conf` under the directory containing `deskflow.exe`.
3. Find the existing section for that Mac. Keep its other settings and add or update just the `modifierAltGr=alt` line. Use the actual client name and avoid duplicate entries.
4. Save the file, restart Deskflow on Windows and wait for the Mac to reconnect.

```ini
[computer_ExampleMac]
name=ExampleMac
modifierAltGr=alt
```

**Computers tab greyed out?** Checking **Advanced → Use a server config file** disables Computers and Hotkeys. Leave that option and its path intact. Deskflow 1.27.0 skips `section: screens` in the external `deskflow-server.conf` and reads per-computer modifiers from the main settings.

**No portable settings file?** Check the Windows startup log for `initial settings file`. Installed builds may use the registry. If the GUI is available, open **Configure Server → Computers**, double-click the Mac and set **Alt Gr** to **Alt** under **Modifier Keys**. The portable file method above is the one verified here.

### Verify and roll back

- On the Mac, focus a text field and press and release the button. In our test macOS received **Right Option, key code 61**, and voice input worked again. For push-to-talk, check that releasing the button ends dictation.
- For diagnostics, temporarily select **Verbose** under **Preferences → Logs** on the Mac. The incoming event can still show `recv key down id=0x0000ef7e`. Look for `key down translated to id=0x0000efea` next. If there is no corresponding incoming event, check the Windows button assignment and connection first.
- Verbose logs can include other keystrokes. Avoid typing sensitive information during the test and restore the previous log level afterwards.
- The mapping affects all AltGr input sent to this Mac. Test any special characters you normally type with AltGr. To undo the change, quit Deskflow on Windows, restore the previous value or remove the line you added, then restart.

## References

Deskflow 1.27.0 · [Windows settings](https://github.com/deskflow/deskflow/blob/v1.27.0/docs/Configuration.md#L27-L34) · [Per-computer modifiers](https://github.com/deskflow/deskflow/blob/v1.27.0/docs/Configuration.md#L160-L174) · [External config handling](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/server/Config.cpp#L630-L644)

| Stage | Deskflow 1.27.0 |
| --- | --- |
| Windows | [VK_RMENU → AltGr](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/platform/MSWindowsKeyState.cpp#L192-L195) · [0xEF7E](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/deskflow/KeyTypes.h#L128) |
| Server | [Load modifierAltGr for the target computer](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/server/Config.cpp#L91-L99) |
| Client | [AltGr keeps the right-hand side when mapped to Alt](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/client/ServerProxy.cpp#L393-L464) · [Translated key log](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/client/ServerProxy.cpp#L577-L586) |
| macOS | [Right Alt 0xEFEA](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/deskflow/KeyTypes.h#L215) → [Right Option](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/platform/OSXKeyState.cpp#L107-L114) · [kVK_RightOption](https://github.com/deskflow/deskflow/blob/v1.27.0/src/lib/platform/OSXKeyState.cpp#L31) |
