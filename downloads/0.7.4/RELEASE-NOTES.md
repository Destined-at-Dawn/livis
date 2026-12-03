# Linius 0.7.4

Linius 0.7.4 是稳定版，适用于 Windows 10/11 x64。可以直接覆盖安装 0.7.2，聊天记录、设置和授权都会保留。

## 这次更新

- 装好聊天蜂插件后可以正常读取微信本地聊天记录，修复 0.7.2 读取不到的问题。
- 读取失败时会说明原因：是还没装读取组件，还是装了但没加载成功，不再一律显示读取不到。
- 插件库新增 Linius 账号与本地凭证入口：可以绑定汇流站账号或 API Token，密码和 Token 只保存在 Windows 凭据管理器，不写进任何文件。
- 汇流站签发的学员凭证可以解锁对应的付费插件。

## 下载

- `Linius-Setup-0.7.4-x64.exe`：Windows 安装包。
- `Linius-Portable-0.7.4-win-x64.zip`：Windows 便携包，解压后双击 `Livis.exe`。
- 两个 `.sha256` 文件用于校验下载完整性。

安装包 SHA-256

eed118e5075dc59612dee4eb840b62d3a8d1ebf2607b0ec8a4175bfbac6edef3

便携包 SHA-256

ba5bee35867c36f0cdfe33565f74a0095ea0b5bcae04867cfcd6bb0fee17671f

官网下载站已同步到 0.7.4。
https://download.yulitongxing.com/
