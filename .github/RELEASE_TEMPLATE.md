# WBLink 发布说明模板 / Release notes template

复制下面的 Markdown 到 GitHub Release，填写两种语言的变更和升级步骤，替换版本号与两份安装器的完整 SHA-256。核实签名状态，确认链接与最终发布文件一致。  
Copy the Markdown into the release. Fill in both languages, replace VERSION and both SHA-256 values, and verify signatures and links against the final assets.

````markdown
[中文使用教程](https://github.com/Solo-T/WBLink/blob/main/GUIDE.md) · [English guide](https://github.com/Solo-T/WBLink/blob/main/GUIDE.en.md) · [更新日志](https://github.com/Solo-T/WBLink/blob/main/CHANGELOG.md) · [Changelog](https://github.com/Solo-T/WBLink/blob/main/CHANGELOG.en.md)

**Windows x64** · [在线安装 / Online](https://github.com/Solo-T/WBLink/releases/download/vVERSION/WBLink-VERSION-Windows-x64-Online.exe) · [内含运行环境 / Setup](https://github.com/Solo-T/WBLink/releases/download/vVERSION/WBLink-VERSION-Windows-x64-Setup.exe)

## VERSION 更新内容

<!-- 主要变化、升级路径和已知限制 -->

## What's new in VERSION

<!-- Changes, upgrade instructions and known limitations -->

## 文件校验 / Verify the downloads

| Windows x64 | SHA-256 | VirusTotal |
| --- | --- | --- |
| [Online.exe](https://github.com/Solo-T/WBLink/releases/download/vVERSION/WBLink-VERSION-Windows-x64-Online.exe) | `ONLINE_SHA256` | [按哈希查询 / Look up](https://www.virustotal.com/gui/file/ONLINE_SHA256/detection) |
| [Setup.exe](https://github.com/Solo-T/WBLink/releases/download/vVERSION/WBLink-VERSION-Windows-x64-Setup.exe) | `SETUP_SHA256` | [按哈希查询 / Look up](https://www.virustotal.com/gui/file/SETUP_SHA256/detection) |

[SHA256SUMS.txt](https://github.com/Solo-T/WBLink/releases/download/vVERSION/SHA256SUMS.txt) · [安全与隐私](https://github.com/Solo-T/WBLink/blob/main/GUIDE.md#安全与隐私) · [Security and privacy](https://github.com/Solo-T/WBLink/blob/main/GUIDE.en.md#security-and-privacy)

在下载目录用 PowerShell 核对对应文件的哈希。不匹配时请勿运行。  
In the download folder, use PowerShell to compare the hash for your installer. Do not run a file if the hash differs.

```powershell
Get-FileHash .\WBLink-VERSION-Windows-x64-*.exe -Algorithm SHA256
```

本版源码未公开，Windows EXE 尚未签名。更新清单已单独签名。VirusTotal 链接只按哈希查询已有报告，可能暂无结果，不能作为安全保证。

WBLink is closed source. The Windows executables do not have Authenticode signatures. The update manifest is signed separately. VirusTotal links look up existing reports by hash. A report may be unavailable and does not guarantee safety.
````
