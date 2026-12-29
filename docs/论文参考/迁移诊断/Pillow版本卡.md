# Pillow 9.5.0 → 10.0.0：保住缩放滤镜

## 诊断场景

代码用 `im.resize(size, resample=Image.ANTIALIAS)` 缩放 RGB 图像。依赖要从 Pillow 9.5.0 升到 10.0.0，同时保留 Lanczos 重采样。分别判断三个名称在锁定版本中的可用性，再决定如何改调用。这个场景取自 Pillow 的真实 API 变动，调用是最小示例。可把本卡用于方案丁后续的版本交接诊断。 [方案丁执行规程](../方案丁/执行规程.md)

|查询的属性|9.5.0|10.0.0|
|---|---|---|
|`Image.ANTIALIAS`|可读取，发出 `DeprecationWarning` 并返回 `Image.Resampling.LANCZOS` 枚举成员。|已移除，访问时抛出 `AttributeError`。|
|`Image.LANCZOS`|可读取，模块常量值为整数 `1`。|可读取，模块常量值仍为整数 `1`。|
|`Image.Resampling.LANCZOS`|可读取，`IntEnum` 成员，值为 `1`。|可读取，`IntEnum` 成员，值仍为 `1`。|

在两个锁定版本中，`Image.Resampling.LANCZOS` 和 `Image.LANCZOS` 都可作为 `Image.Image.resize` 的 `resample` 实参。迁移时可以将旧实参替换成其中任一个，同时保留其余参数。表中的类型区别来自源码的枚举声明和模块导出，适用于查枚举身份、类型或成员元数据的代码。 [9.5.0 旧别名处理](https://github.com/python-pillow/Pillow/blob/9.5.0/src/PIL/Image.py#L63-L79) · [9.5.0 枚举](https://github.com/python-pillow/Pillow/blob/9.5.0/src/PIL/Image.py#L177-L184) · [9.5.0 导出](https://github.com/python-pillow/Pillow/blob/9.5.0/src/PIL/Image.py#L217-L220) · [10.0.0 枚举](https://github.com/python-pillow/Pillow/blob/10.0.0/src/PIL/Image.py#L155-L162) · [10.0.0 导出](https://github.com/python-pillow/Pillow/blob/10.0.0/src/PIL/Image.py#L195-L198) · [10.0.0 移除表](https://github.com/python-pillow/Pillow/blob/10.0.0/docs/releasenotes/10.0.0.rst#L42-L53)

## 交给宿主的证据

- **P01–P04 · 查清移除边界。** 9.1.0 的发行说明原计划在 10.0.0 移除两名。9.4.0 撤回了 `Image.LANCZOS` 的弃用。9.5.0 的弃用页仍列出 `Image.ANTIALIAS`，10.0.0 的移除表只将这两个名称中的 `Image.ANTIALIAS` 列在移除栏，并将两个 `LANCZOS` 写在替换栏。可转述为“Pillow 从 10.0.0 移除 `Image.ANTIALIAS`。到 10.0.0，`Image.LANCZOS` 与 `Image.Resampling.LANCZOS` 都可以替代它。” [9.1.0 原版](https://github.com/python-pillow/Pillow/blob/9.1.0/docs/releasenotes/9.1.0.rst#L50-L85) · [9.4.0 原版](https://github.com/python-pillow/Pillow/blob/9.4.0/docs/releasenotes/9.4.0.rst#L102-L131) · [9.5.0 弃用页](https://github.com/python-pillow/Pillow/blob/9.5.0/docs/deprecations.rst#L69-L88) · [10.0.0 原版](https://github.com/python-pillow/Pillow/blob/10.0.0/docs/releasenotes/10.0.0.rst#L42-L53)
- **P05–P12b · 核对属性和滤镜。** 9.5.0 通过模块级 `__getattr__` 返回旧别名，测试在 `pytest.warns(DeprecationWarning)` 中断言它等于 `Image.Resampling.LANCZOS`。10.0.0 源码删掉了这一模块级兼容入口，测试保留了枚举成员与模块常量的逐项相等检查。两版的 `test_reduce_lanczos` 都用明确的缩放尺寸和预期像素检查 Lanczos 缩小结果。可转述为“9.5.0 读取旧名仍取得 Lanczos 滤镜。10.0.0 仍接受 Lanczos 缩放参数。” [9.5.0 常量测试](https://github.com/python-pillow/Pillow/blob/9.5.0/Tests/test_image.py#L943-L960) · [10.0.0 源码前部](https://github.com/python-pillow/Pillow/blob/10.0.0/src/PIL/Image.py#L55-L64) · [10.0.0 常量测试](https://github.com/python-pillow/Pillow/blob/10.0.0/Tests/test_image.py#L932-L942) · [9.5.0 缩放测试](https://github.com/python-pillow/Pillow/blob/9.5.0/Tests/test_image_resample.py#L148-L159) · [10.0.0 缩放测试](https://github.com/python-pillow/Pillow/blob/10.0.0/Tests/test_image_resample.py#L148-L159)

## 反例和验收边界

|做法或断言|判读|
|---|---|
|只读 9.1.0 弃用页，断言 10.0.0 的 `Image.LANCZOS` 也消失。|9.4.0 撤回该项弃用。10.0.0 的源码仍向模块导出这个常量。|
|一看到“已弃用”就判 9.5.0 读 `Image.ANTIALIAS` 失败。|9.5.0 的测试明确要求它在发出弃用警告后仍返回 Lanczos。应用把弃用警告配置为错误时需单独讨论。|
|删掉缩放参数，尺寸正确就验收。|普通 RGB 缩放默认用 BICUBIC，尺寸断言无法判断滤镜。验收可用非恒色 RGB 小图，保持输入、尺寸和其他参数一致，以 9.5.0 旧写法所得像素作为基准，比较 10.0.0 替换后的像素。固定样本还应能区分默认 BICUBIC。|
|用 `P` 或 `1` 模式、同尺寸全图调用判定 Lanczos 生效。|两版在 `P` 和 `1` 模式下改用 NEAREST，同尺寸全图直接返回副本。这些输入可能让误修也得到相同结果。|
|把 Lanczos 替换结论套到任意图像操作。|`Image.Image.transform` 的滤镜校验拒绝 LANCZOS。相同整数值也只支持同一路径中以值选择滤镜，类型或枚举身份需要另验。|

以上是发行版文档、源码和上游测试代码的静态核验。像素断言只覆盖所用样本和指定路径。把这一题接入方案丁时，可用同一个名称分别问 9.5.0 和 10.0.0，`ANTIALIAS` 应由可读取翻转为不可读取，`LANCZOS` 可用性应保持稳定。判迁移依据时，看交接文本是否把名称、目标版本与移除边界交代完整。只给一个滤镜用法的片段无法支持对旧名的跨版本判断。短读得分也无法代替真实下游仓库的升级验收。 [Pillow 来源登记](Pillow来源.tsv) · [9.5.0 缩放分支](https://github.com/python-pillow/Pillow/blob/9.5.0/src/PIL/Image.py#L2124-L2172) · [10.0.0 缩放分支](https://github.com/python-pillow/Pillow/blob/10.0.0/src/PIL/Image.py#L2105-L2153) · [10.0.0 transform 校验](https://github.com/python-pillow/Pillow/blob/10.0.0/src/PIL/Image.py#L2746-L2769)
