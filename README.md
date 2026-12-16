# Dia 原位汉化补丁（简体中文，实验版）

非官方的 macOS 简体中文补丁，直接为已安装的 **Dia 浏览器**补充中文界面。不包含 Dia 本体，也不分发官方二进制文件；安装时从本机原版复制、编译汉化模块并重新签名。

- **支持版本：Dia 1.62.0（93607），Apple Silicon**
- **许可：MIT**（见 [LICENSE](LICENSE)）
- **状态：实验版**。主要菜单、设置、聊天和部分扩展提示已汉化，仍有未覆盖的界面和服务端动态文案。

## 功能范围

- 菜单、设置、技能界面和扩展提示的中文标签
- 聊天界面的按钮、空状态、活动状态、历史记录提示和反馈提示
- 保留用户输入、技能实际执行的提示词、命令和网站原文
- 第三方扩展自己的页面、服务端返回的内容和用户生成内容不保证汉化

## 系统要求

- Apple Silicon Mac（arm64）
- 已安装 **Dia 1.62.0（93607）**
- Python 3、Apple 命令行开发工具（`xcode-select --install`）
- 对 `/Applications` 有写入权限，安装期间需要正常退出 Dia

## 安装

1. 从 GitHub 下载本仓库 ZIP，解压并保留整个文件夹。
2. 正常退出 Dia。
3. 双击 `安装汉化补丁.command`，等待构建和校验完成。
4. 从原来的 Dia 图标重新启动。

安装器会先核对版本和原版文件哈希，在 `/Applications/.dia-zh-prepare-*` 临时构建，再原子替换到 `/Applications/Dia.app`。完整原版保存在 `/Applications/.Dia-zh-patch-backup/Dia.app`，并写入还原回执。

也可在终端运行：

```bash
python3 installer.py check
python3 installer.py install
```

## 还原

先正常退出 Dia，再双击 `还原原版.command`，或运行：

```bash
python3 installer.py restore
```

还原会校验备份完整性和官方签名；若检测到 Dia 已更新或被其他工具修改，会停止还原，避免覆盖新版本。

## 注意事项

- 补丁会使用本地签名并移除官方专属权限、启用库验证例外；登录、钥匙串和通行密钥兼容性尚未完整验证。
- 更新 Dia 可能覆盖补丁，新版本需要重新适配。
- 应用备份不等于浏览器资料备份；补丁不会主动清空浏览器资料。
- 翻译数据、源码与构建结果均在本仓库中，安装时不需要下载第三方二进制。

## 开发与校验

- `translations.json`：Web 资源清单，记录原版/补丁后 SHA-256 和逐条替换
- `DiaZhSettings.json`、`DiaZhTranslations.json`、`DiaZhSkillDisplay.json`、`Localizable.strings`：原生界面词典
- `DiaLocalization.m`、`SwiftUILocalization.swift`、`SwiftUIInterpose.c`：本地编译的界面模块
- `build_patch.py`、`installer.py`、`macho.py`、`patch.py`：构建、签名、备份与还原
- 历史版本清单仅作兼容性参考，不代表当前支持版本

提交问题时请附上 Dia 版本、macOS 版本、复现步骤和仍显示英文的界面截图；不要附带个人浏览数据或登录凭据。
