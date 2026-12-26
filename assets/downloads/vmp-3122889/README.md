# 文章附件与验证范围

配套文章：**AI 时代的端上代码保护：从 VMP 逆向实测到可信执行芯片设想**。

与 [文章第 7 章机制对应表](/2026/12/21/vmprotect-312-ultra-reverse/#section-7-1) 同步。

| 附件 | 内容 | 使用说明 |
|---|---|---|
| [analysis-samples.zip](analysis-samples.zip) | 自建默认版 / 指定全开版 APK、未保护基线及应用源码 | 解压后读根目录 README.md；两个保护构建不能混用 |
| [demo-v2.zip](demo-v2.zip) | Demo v2 源码、构建脚本、ARM64 输出、APK、受限 ELF 与 UI 证据 | 根 README 导航到 work/vmp_demo/README.md 及两个子项目说明 |
| [CrackMe-vmp.apk](CrackMe-vmp.apk) | 与 Demo 包中相同的测试 APK | 只包含 arm64-v8a；已有两设备三组 UI 记录 |
| [manifest.json](manifest.json) | 附件大小、SHA-256、说明同步版本及 UI 哈希绑定 | ZIP 内 MANIFEST.json 另记录逐文件哈希，覆盖 README 而排除清单自身 |
| [UI 记录](ui/results.json) | 六组输入 / 结果与截图哈希 | 截图与 JSON 位于 ui/，绑定指定 APK |

Demo 以自定义逻辑 handler、显式 entry key、单 bank、受限 API 和预制 ELF stage 对照 VMP 实测机制；没有商业 VMProtect 格式兼容、任意 ELF 转换或物理寄存器 trampoline。分析包未包含大型 trace、全部脚本和运行时镜像，不能仅凭附件重跑全文所有统计。

既有验证：每台 Demo1 41 组、Demo2 1,222 组模型比较（其中 229 个非 NULL 输入对照原保护库）、VM 专项与 20,000 次变异、ELF 回填、两设备各三组 UI。具体范围和复现依赖见包内说明；本次更新说明并重新打包，没有重跑 native / UI。

UI 绑定 APK SHA-256 `9cbbf4088a970245cc643e1f05af4dd23258e0b913c645027bec640ca3935f7e`。正确注册码显示“正确！注册码验证通过。”；错误注册码与 short 显示“注册码错误，再试一次。”。重建 / 重签名后的新哈希需另测。

下载包不含签名私钥和商业保护工具。可信芯片、PUF、TEE 及协议仍为文章设计草案、NOT RUN。附件随本文提供，文件版本与验证范围以清单和包内说明为准。
