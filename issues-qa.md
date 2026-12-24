# MarkItDown Windows 常见报错问答：免 Python 图形界面排错速查

> 与 README 配套的 3 组高频问答。内容为独立整理，非 MarkItDown 官方支持渠道；相关名称及商标归其权利人所有。

## Q1：`pip install "markitdown[all]"` 提示需要 Microsoft Visual C++ 14.0，构建 wheel 失败怎么办？

**常见报错**

```text
error: Microsoft Visual C++ 14.0 or greater is required. Get it with "Microsoft C++ Build Tools"
ERROR: Failed building wheel for lxml
```

**报错原因：** 当前 Python 版本没有拿到对应的预编译依赖包，pip 尝试从源码编译，而系统缺少 C++ 编译环境；常见于较新的 Python 版本或刚装好的精简系统。

**简短解决思路：** 不想折腾编译，可直接用已封装运行时和依赖的 Windows GUI 包；若必须用命令行，可安装 Microsoft C++ Build Tools，或换用项目支持的 Python 版本后重试，不要无限重复同一条失败命令。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q2：安装时出现 `SSLEOFError`、`UNEXPECTED_EOF_WHILE_READING` 或证书校验失败？

**常见报错**

```text
SSLError(SSLEOFError(8, '[SSL: UNEXPECTED_EOF_WHILE_READING] EOF occurred in violation of protocol (_ssl.c:1000)'))
ERROR: Could not find a version that satisfies the requirement markitdown (from versions: none)
```

**报错原因：** HTTPS 连接被代理、VPN、校园网或安全软件中断，或者代理使用的证书不被当前 Python 信任。末尾的“找不到版本”并非包真的不存在，而是 pip 没拿到索引响应。

**简短解决思路：** 先换到稳定网络，检查系统代理和 VPN；需要长期使用公司代理时，让管理员提供受信任的证书并完成配置。想完全避开 pip 的 TLS 环节，可直接使用免 Python 环境的 Windows GUI 包，不建议关闭 SSL 校验。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】

## Q3：pip 一直卡在下载，最后报 `ReadTimeoutError` 或提示连接 pypi.org 超时？

**常见报错**

```text
WARNING: Retrying ... after connection broken by 'ConnectTimeoutError(..., 'Connection to pypi.org timed out. (connect timeout=15)')': /simple/markitdown/
ERROR: ReadTimeoutError: HTTPSConnectionPool(host='files.pythonhosted.org', port=443): Read timed out.
```

**报错原因：** 当前网络访问 PyPI 或文件服务器很慢、丢包，代理不稳定；`[all]` 会带入多种文档、音频相关依赖，下载体积更大，更容易在途中超时。

**简短解决思路：** 手动路线可以切换稳定网络、为 pip 设置合适的代理或使用可信镜像，并适当增大超时后重试；若只想转换文档，直接使用已把依赖打包好的 Windows GUI，避免反复下载。

**统一下载入口：** 【替换为你的Cloudflare中转页网址】
