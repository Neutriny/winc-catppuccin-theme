# Winc 自定义主题放置路径

主题文件 `catppuccin_mocha.json`（Catppuccin Mocha）在 Windows / macOS / Linux 上应放到用户主题目录的 `themes` 文件夹中。

## 效果预览

Catppuccin Mocha

![Catppuccin Mocha 主题效果](catppuccin_mocha.png)

Catppuccin Macchiato

![Catppuccin Macchiato 主题效果](catppuccin_macchiato.png)

Catppuccin Frappé

![Catppuccin Frappé 主题效果](catppuccin_frappe.png)

Catppuccin Latte

![Catppuccin Latte 主题效果](catppuccin_latte.png)

## Windows

```
%APPDATA%\winc\themes\catppuccin_mocha.json
```

完整示例：

```
C:\Users\<用户名>\AppData\Roaming\winc\themes\catppuccin_mocha.json
```

便携版 winc 的配置保存在 `winc.exe` 旁的 `data` 目录，主题放在：

```
<winc.exe 所在目录>\data\themes\catppuccin_mocha.json
```

## macOS

```
~/Library/Application Support/winc/themes/catppuccin_mocha.json
```

完整示例：

```
/Users/<用户名>/Library/Application Support/winc/themes/catppuccin_mocha.json
```

## Linux

```
~/.config/winc/themes/catppuccin_mocha.json
```

如果设置了 `XDG_CONFIG_HOME`，则使用：

```
$XDG_CONFIG_HOME/winc/themes/catppuccin_mocha.json
```

## 使用步骤

1. 将 `catppuccin_mocha.json` 放入上面对应系统的 `themes` 目录；目录不存在时请先创建 `themes` 文件夹。
2. 保存主题文件后 winc 会立即重新加载；若未生效，可重启 winc。
3. 打开「设置 → 外观 → 深色主题」，选择 **Catppuccin Mocha**。

## 其他 Catppuccin 风味

同一主题目录下还提供另外三种风味：

| 风味 | 文件名 | 模式 | 选择位置 |
| --- | --- | --- | --- |
| Mocha | `catppuccin_mocha.json` | 深色 | 外观 → 深色主题 |
| Macchiato | `catppuccin_macchiato.json` | 深色 | 外观 → 深色主题 |
| Frappé | `catppuccin_frappe.json` | 深色 | 外观 → 深色主题 |
| Latte | `catppuccin_latte.json` | 浅色（base：`winc-day`） | 外观 → 浅色主题 |

## 说明

- `%APPDATA%` 在 Windows 上通常等于 `C:\Users\<用户名>\AppData\Roaming`。
- `~` 表示当前用户的主目录（Windows 为 `C:\Users\<用户名>`，macOS 为 `/Users/<用户名>`，Linux 为 `/home/<用户名>`）。
- 主题目录与配置文件 `config.json` 位于同一用户配置目录下：
  - Windows：`%APPDATA%\winc\`
  - macOS：`~/Library/Application Support/winc/`
  - Linux：`~/.config/winc/`（或 `$XDG_CONFIG_HOME/winc/`）
