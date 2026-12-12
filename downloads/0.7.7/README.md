# Linius 0.7.7 下载材料

公开仓库只保留下载说明、校验材料和示例。核心程序源码、付费插件实现、授权服务和密钥材料不在这里。

- 安装包：`Linius-Setup-0.7.7-x64.exe`
- 便携包：`Linius-Portable-0.7.7-win-x64.zip`
- 数据目录：`%LOCALAPPDATA%\Livis\data`（沿用改名前的目录，覆盖安装后数据和授权保留）
- 下载地址：https://github.com/Destined-at-Dawn/livis/releases/tag/v0.7.7 或 https://download.yulitongxing.com/

校验方法：

```powershell
Get-FileHash .\Linius-Setup-0.7.7-x64.exe -Algorithm SHA256
```

结果应与同目录 `Linius-Setup-0.7.7-x64.exe.sha256` 中的值一致。
