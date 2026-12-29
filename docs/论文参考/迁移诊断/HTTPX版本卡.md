# HTTPX 0.27.2 → 0.28.0 迁移诊断

源版本是 2024 年 8 月 27 日发布的 0.27.2，目标版本是 2024 年 11 月 28 日发布的 0.28.0。0.27.2 的发布说明只列本次补丁的 `URLTypes` 恢复（HX28）。代理和应用快捷参数的弃用要回看 0.26.0 和 0.27.0，移除则见 0.28.0。《[HTTPX来源.tsv](HTTPX来源.tsv)》给出发行标签、对应提交、源码行号、原文短引及对应中文。 [0.27.2 发布说明](https://github.com/encode/httpx/releases/tag/0.27.2) · [0.28.0 发布说明](https://github.com/encode/httpx/releases/tag/0.28.0) · [历次变更](https://github.com/encode/httpx/blob/0.28.0/CHANGELOG.md#L49-L68)

## 可交回宿主的证据

|调用位置与前提|等价中文证据与迁移判断|原文定位|
|---|---|---|
|`Client` 或 `AsyncClient` 构造函数收到 `proxies=…`|0.27.2 仍接收 `proxies`，真值触发 `DeprecationWarning`。0.28.0 移除此关键字，传入即在参数绑定时产生 `TypeError`。检查包装层转发的 `**kwargs`，即使配置生成的是 `proxies=None` 或空字典，目标版本也必须移除这个键。|HX01、HX03–HX07|
|所有请求共用一个显式代理|两版构造函数都接收单数 `proxy`。迁移单个代理 URL 时可用 `proxy=原URL`。在 0.28.0，单值生成 `all://` 路由。|HX02、HX03–HX06、HX12、HX14|
|原 `proxies` 字典按协议、域名或端口分流|0.28.0 用 `mounts` 保留路由键。同步客户端的代理项使用 `HTTPTransport(proxy=…)`，异步使用 `AsyncHTTPTransport(proxy=…)`。值为 `None` 的规则会回退到客户端默认 transport，应保留这类例外。默认 transport 是普通连接池时，该规则直连。|HX08、HX13–HX17、HX29|
|构造函数收到 `app=…`，原本用来请求进程内应用|0.27.2 已弃用该快捷入口，缺省 transport 时，同步构造器创建 `WSGITransport(app=…)`，异步构造器创建 `ASGITransport(app=…)`。0.28.0 移除构造器的 `app`，改为 `Client(transport=WSGITransport(app=…))` 或 `AsyncClient(transport=ASGITransport(app=…))`，并保留原有请求基准地址。两类目标版上游测试均断言应用返回 HTTP 200 和预期内容。|HX01–HX06、HX09–HX11、HX18–HX19、HX27|
|代码依靠环境变量设置代理|0.28.0 在 `proxy` 未设置、`trust_env=True` 且未显式传入 `transport` 时读取环境代理，仍支持 `NO_PROXY`。显式单数 `proxy` 走自己的代理映射。复现直连分支时应控制环境，特别是旧配置用了 `proxies={}` 的场合。|HX03–HX04、HX12–HX13、HX17、HX20|

## 反例和核验边界

- 0.28.0 的 `Client` 类文档字符串仍列着 `proxies`。据此断定可以继续传参，会与该版本的发布说明和实际构造签名冲突。搜索结果含有 `proxies` 这个词时，应打开定义定位调用入口。 [HX21](https://github.com/encode/httpx/blob/0.28.0/httpx/_client.py#L620-L624) · [HX05](https://github.com/encode/httpx/blob/0.28.0/httpx/_client.py#L642-L663)
- 把 `proxies={"http://": p1, "https://": p2}` 改名为 `proxy={…}`，不能保留分流。把同一个字典原样传给 `mounts` 也会留下 URL 字符串，匹配时客户端期望的是 transport。上游 0.28.0 路由测试检查匹配后的连接池及代理地址。映射键写 `"https://"` 指定的是请求目标的协议，代理 URL 仍可能以 `http://` 开头。 [HX12](https://github.com/encode/httpx/blob/0.28.0/httpx/_client.py#L239-L251) · [HX14](https://github.com/encode/httpx/blob/0.28.0/docs/advanced/proxies.md#L8-L36) · [HX16](https://github.com/encode/httpx/blob/0.28.0/tests/client/test_proxies.py#L88-L99)
- 0.27.2 的 `proxies={}` 在构建代理映射前经 `proxies or proxy` 处理，所以不能仅凭空字典推定直连。两个真值代理参数并传会警告并触发 `RuntimeError`，不能用同时传两种参数来兼容这两个版本。如果旧调用同时传了 `app` 与显式 `transport`，0.27.2 先返回显式 transport，迁移时应保留它。 [HX03](https://github.com/encode/httpx/blob/0.27.2/httpx/_client.py#L676-L704) · [HX09](https://github.com/encode/httpx/blob/0.27.2/httpx/_client.py#L726-L743) · [HX22](https://github.com/encode/httpx/blob/0.27.2/tests/client/test_proxies.py#L319-L330)
- 顶层 `httpx.get(..., proxy=…)` 在 0.28.0 有此参数，实例方法 `client.request` 的签名没有。应用 transport 自身仍接收 `app`。ASGI 应用的 lifespan 事件需由外层负责。涉及 SOCKS 时，0.27.2 的 `Proxy` 拒绝 `socks5h`。0.28.0 的上游测试用 `socks5h` 创建同步和异步 SOCKS 连接池，实际连通和解析行为需另验。 [HX23](https://github.com/encode/httpx/blob/0.28.0/httpx/_api.py#L174-L186) · [HX24](https://github.com/encode/httpx/blob/0.28.0/httpx/_client.py#L773-L789) · [HX25](https://github.com/encode/httpx/blob/0.28.0/docs/advanced/transports.md#L143-L147) · [HX26](https://github.com/encode/httpx/blob/0.28.0/tests/client/test_proxies.py#L16-L28) · [HX30](https://github.com/encode/httpx/blob/0.27.2/httpx/_config.py#L325-L338)

## 用于交接复核

拿到旧调用和目标版本后，记录具体构造器、关键字、参数形状，以及需要保留的一条行为。单代理可查代理配置，分流要查匹配与未命中分支，进程内应用要实际发出请求并核对返回。只有 0.28.0 发布说明时，可以判断旧关键字已移除。若材料没给出代理配置形状或应用类型，应保留条件式结论。只收到 0.27.2 的弃用警告时，可以判断旧版仍接受相应关键字，目标版是否接受需要补查。

本卡从官方发行说明和对应提交回读。发布说明、源码、上游测试来自同一项目。上游测试的断言是可查证的验收线索，本卡未运行 HTTPX。分析证据交接时，先核对当次宿主实际收件能否看到版本和调用限定，再用独立运行验收代码。 [自然交接与救援复核](../方案丁/自然交接与救援复核.md)
