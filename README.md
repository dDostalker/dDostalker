<img src="assets/accesscode.png" width="100%" alt="dDostalker">

<p align="center">
  觌蕤 · <a href="https://ddostalker.github.io/">浮生若梦</a> · <a href="https://github.com/dDostalker?tab=repositories">公开仓库</a>
</p>

<p align="center">
  <a href="https://github.com/dDostalker?tab=overview"><img width="41%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=dDostalker&amp;theme=github_dark&amp;hide_logo=true" alt="GitHub 贡献统计，包括提交、PR、Issue 和参与的仓库数"></a>
  <a href="https://github.com/dDostalker?tab=repositories"><img width="56%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=dDostalker&amp;theme=github_dark&amp;hide_logo=true" alt="按提交次数统计的主要编程语言"></a>
</p>

### 部分已合并的 PR

| 项目 | PR | 改动 |
| --- | ---: | --- |
| Servo | [#46181](https://github.com/servo/servo/pull/46181) | 修复 Windows 下 GStreamer 安装参数拼接错误和开发包漏装问题 |
| smallvec | [#450](https://github.com/smallvec/smallvec/pull/450) | 修复空向量扩容时的堆内存泄漏 |
| Zed | [#41840](https://github.com/zed-industries/zed/pull/41840) | 避免 Windows 路径选择器重复插入当前目录 |
| rk8s | [#438](https://github.com/rk8s-dev/rk8s/pull/438) | 将单机容器网络迁到 Netavark，改用 Aardvark DNS |
| rk8s | [#504](https://github.com/rk8s-dev/rk8s/pull/504) | 将网络状态文件保留到 `teardown` 完成后再删除 |
| rk8s | [#571](https://github.com/rk8s-dev/rk8s/pull/571) | 修复对已停止的容器执行 `compose down` 时的 panic |
| Libra | [#59](https://github.com/libra-tools/libra/pull/59) | 支持 `rm --ignore-unmatch`，修正 `rm -f` 的删除范围 |

[查看全部已合并的 PR](https://github.com/pulls?q=is%3Apr+author%3AdDostalker+is%3Amerged) · [我在其他账号和组织提交的 PR](https://github.com/pulls?q=is%3Apr+author%3AdDostalker+-user%3AdDostalker)

### 部分 Issue

| 项目 | Issue | 问题 |
| --- | ---: | --- |
| clash-rs | [#1739](https://github.com/oxi-proxy/clash-rs/issues/1739) | Hysteria2 解码器将分片到达、尚未收齐的响应误判为协议错误 |
| rk8s | [#577](https://github.com/rk8s-dev/rk8s/issues/577) | `rkforge ps -f` 等选项的行为与 Docker、Podman 不一致 |
| Zed | [#52480](https://github.com/zed-industries/zed/issues/52480) | 在 Wayland 下打开大型 GIF 后编辑器崩溃 |
| Libra | [#55](https://github.com/libra-tools/libra/issues/55) | `rm -f` 会误删未跟踪的文件 |

[查看全部 Issue](https://github.com/issues?q=is%3Aissue+author%3AdDostalker)

### 调试手记

<details>
<summary>Servo · Windows 上的 GStreamer 安装为什么会失败？</summary>

在 `windows.py` 里，MSI 路径的结束引号和 `TARGETDIR` 之间少了一个空格。`msiexec` 把两者当成同一个参数，尝试打开一个不存在的文件。把命令行简化后，差别只有一处。

```diff
- "package.msi"TARGETDIR="..."
+ "package.msi" TARGETDIR="..."
```

还有一种情况连安装程序都不会启动。原来的检查只看 `ffi-7.dll` 是否存在。装过运行时的机器已经有这个文件，脚本就会跳过开发包。修复时把运行时和开发包的检查分开了。

[查看 windows.py 的改动](https://github.com/servo/servo/pull/46181/files)

</details>

<details>
<summary>smallvec · 为什么 <code>len == 0</code> 时还需要 <code>realloc</code>？</summary>

在 `smallvec 2.0.0-alpha.12` 上，这三行就能复现泄漏。

```rust
let mut v: SmallVec<u8, 4> = SmallVec::with_capacity(16);
v.grow(32);
drop(v);
```

这里最多能内联存放 4 个字节，预留 16 字节时就用到了堆。进入 `grow` 时，`len == 0` 和 `was_on_heap == true` 同时成立。旧分支直接调用 `alloc`，用新指针覆盖旧指针，导致 `drop` 只能释放第二块内存。

```diff
- let new_ptr = if len == 0 || !was_on_heap {
+ let new_ptr = if !was_on_heap {
```

我用自定义全局分配器记录作用域前后的计数差。修复前，单次扩容后有 1 块未释放。从 `SmallVec::new()` 开始循环 8 次 `grow(8 << i)` 和 `clear()`，则有 7 块未释放。第一次从内联存储切到堆，后七次都丢掉了旧指针。

[分配器与复现代码](https://github.com/smallvec/smallvec/pull/450) · [src/lib.rs 的改动](https://github.com/smallvec/smallvec/pull/450/files)

</details>

<details>
<summary>Zed · <code>OpenPathDelegate</code> 的候选项去重</summary>

Windows 下添加 Python 虚拟环境时，输入 `C:\`，反复删除、补回末尾的反斜杠。当前目录会多次出现在候选列表中。

在 `open_path_prompt.rs` 中，`should_prepend_with_current_dir` 只决定当前目录是否应该置顶。当 `new_entries` 已经包含该路径时，再执行 `insert(0, …)` 就会产生重复项。

```rust
let current_dir_in_new_entries = new_entries
    .iter()
    .any(|entry| &entry.path.string == current_dir);
```

我在插入前增加了 `&& !current_dir_in_new_entries`。这次检查只针对当前路径，找到第一个匹配项就停止，保留其余候选项的顺序。

[修复前后录屏](https://github.com/zed-industries/zed/pull/41840) · [file_finder 的改动](https://github.com/zed-industries/zed/pull/41840/files)

</details>
