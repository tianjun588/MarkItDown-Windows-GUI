# MarkItDown Windows GUI：免 Python 环境开箱即用，告别 pip 安装失败

> 面向 Windows 10/11 的独立使用笔记。MarkItDown 名称及商标归其权利人所有，本页不是官方发布页。

MarkItDown 可以把多种常见文档转换为 Markdown，方便用作大模型知识库、笔记或检索系统的原料。但在 Windows 上从命令行安装，常常先被编译工具、SSL 报错和网络超时耗光耐心。下面整理 3 类典型日志，以及不用装 Python、直接使用图形界面的方法。

## 一、痛点与报错日志

> 以下为常见报错日志示例，依赖包名、版本、行号和对象地址会随 Python 版本与网络环境变化。

### 1. pip 安装失败：构建 wheel 缺少 C++ 编译工具

执行 `pip install "markitdown[all]"` 后，下载到一半开始编译扩展，最后构建失败：

```text
PS C:\Users\me> pip install "markitdown[all]"
Collecting markitdown[all]
...
Building wheels for collected packages: lxml
  Building wheel for lxml (pyproject.toml) ... error
  error: subprocess-exited-with-error
  ...
  error: Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools": https://visualstudio.microsoft.com/visual-cpp-build-tools/
  [end of output]
...
ERROR: Failed building wheel for lxml
```

**常见原因：** 当前 Python 版本没有对应的预编译 wheel，pip 退回源码编译；电脑又没装 Visual C++ Build Tools，构建就失败了。重跑同一条命令通常仍会失败。

### 2. SSL 报错：握手被中断或证书校验失败

安装时反复出现 `Could not fetch URL`、`SSLEOFError`，或者提示 SSL 证书不受信任：

```text
PS C:\Users\me> pip install markitdown
WARNING: Retrying (Retry(total=4, connect=None, read=None, redirect=None, status=None)) after connection broken by 'SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1000)'))': /simple/markitdown/
...
ERROR: Could not find a version that satisfies the requirement markitdown (from versions: none)
ERROR: No matching distribution found for markitdown
```

**常见原因：** 公司代理、校园网、VPN 或安全软件对 HTTPS 进行了拦截，Python 不信任其证书；也可能是代理协议配置错误。最后的“找不到包”只是表象，真正的线索在上面的 SSL 警告里。

### 3. 网络超时：连接 PyPI 或下载 whl 时 Read timed out

即使 SSL 没有报错，也可能卡在下载依赖：

```text
WARNING: Retrying (Retry(total=3, connect=None, read=None, redirect=None, status=None)) after connection broken by 'ConnectTimeoutError(<pip._vendor.urllib3.connection.HTTPSConnection object at 0x000001F0B6C0D3D0>, 'Connection to pypi.org timed out. (connect timeout=15)')': /simple/markitdown/

ERROR: ReadTimeoutError: HTTPSConnectionPool(host='files.pythonhosted.org', port=443): Read timed out.
```

**常见原因：** 到 PyPI 或文件下载服务器的链路慢、丢包、被限速，或者代理不稳定。带 PDF、Office、音频等额外组件的安装包依赖较多，更容易在下载阶段中断。

## 二、解决方案：免环境一键运行，Windows 图形界面开箱即用

MarkItDown Windows GUI 把 Python 运行时、转换核心和常用文档解析依赖封装成桌面程序，不需要打开命令行，不用执行 `pip install`，也不要求电脑预先安装 Python。

1. **下载并核对来源**：通过下方统一下载入口获取 Windows GUI 包，不要从来路不明的“绿色版”站点下载。
2. **完整解压**：解压到纯英文、可写的目录，例如 `D:\Tools\MarkItDown-Win`。不要直接在压缩包里运行，也不要把单个 exe 拖到桌面后删除原文件夹。
3. **双击打开 GUI**：运行主程序或一键启动器。首次启动可能稍慢，若系统出现安全提示，先核对文件来源，再按组织允许的方式处理。
4. **选择文件并转换**：在图形界面中添加需要转换的 PDF、Word、PowerPoint、Excel、HTML、图片或文本文件，选择输出位置，然后执行转换。实际支持的格式以当前 GUI 版本为准。
5. **保存 Markdown**：打开生成的 `.md` 文件检查标题、表格、列表和正文是否完整，再导入笔记软件、知识库或大模型工作流。扫描版 PDF、图片中的文字能否识别取决于包内是否带有 OCR 能力，不能仅凭扩展名判断。

### 使用前需要知道

- 免 Python 环境指的是本地桌面程序已封装运行时，不需要你安装 Python、配置 `PATH` 或从 PyPI 下载依赖；调用在线模型、在线转换等能力时仍需网络。
- 图形界面不是官方发行版。转换敏感合同、财务报表等文件前，请确认工具的数据流向和所在组织的合规要求。
- 手动安装遇到 SSL 报错时，不要用 `--trusted-host` 或关闭证书校验来长期“绕过”；应修复代理、网络或系统证书，或直接使用已封装依赖的 GUI 包。
- 手动安装遇到编译失败时，应改用与项目匹配的 Python 版本和预编译 wheel，或安装 Visual C++ Build Tools；解决一次环境问题后再升级依赖，避免反复覆盖安装。

更多同类问题可查看配套的 [issues-qa.md](./issues-qa.md)。

## 三、统一下载入口

**MarkItDown Windows GUI 免环境包：** 【替换为你的Cloudflare中转页网址】

> 入口为 Cloudflare 中转页，文件版本与使用说明以页面展示为准。
