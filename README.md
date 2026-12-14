<img src="assets/accesscode.png" width="100%" alt="dDostalker">

<p align="center">
  觌蕤　 ·　 <a href="https://ddostalker.github.io/">浮生若梦</a>　 ·　 <a href="https://github.com/pulls?q=is%3Apr+author%3AdDostalker+is%3Amerged">Pull requests</a>　 ·　 <a href="https://github.com/issues?q=is%3Aissue+author%3AdDostalker">Issues</a>
</p>

### 开源贡献

| 项目 | 已合并的改动 | 我报告的问题 |
| --- | --- | --- |
| smallvec | [#450](https://github.com/smallvec/smallvec/pull/450) 修复空向量扩容时的内存泄漏 | |
| rk8s | [#438](https://github.com/rk8s-dev/rk8s/pull/438) 迁移到 Netavark， [#504](https://github.com/rk8s-dev/rk8s/pull/504) 调整网络状态文件的清理时机， [#571](https://github.com/rk8s-dev/rk8s/pull/571) 修复 `compose down` 的 panic | [#577](https://github.com/rk8s-dev/rk8s/issues/577) `rkforge ps -f` 等选项与 Docker、Podman 的行为不一致 |
| Zed | [#41840](https://github.com/zed-industries/zed/pull/41840) 修复 Windows 路径选择器里的重复项 | [#52480](https://github.com/zed-industries/zed/issues/52480) 在 Wayland 下打开大型 GIF 后崩溃 |
| Libra | [#59](https://github.com/libra-tools/libra/pull/59) 实现 `rm --ignore-unmatch`，修正 `-f` 的删除范围 | [#55](https://github.com/libra-tools/libra/issues/55) `rm -f` 会误删未跟踪的文件 |
| clash-rs | | [#1739](https://github.com/oxi-proxy/clash-rs/issues/1739) Hysteria2 解码器把没收齐的响应当成协议错误 |

### 调试手记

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

我用自定义全局分配器记录作用域前后的计数差。修复前，单次扩容后有 **1** 块未释放。从 `SmallVec::new()` 开始循环 8 次 `grow(8 << i)` 和 `clear()`，则有 **7** 块未释放。第一次从内联存储切到堆，后七次都丢掉了旧指针。

[分配器与复现代码](https://github.com/smallvec/smallvec/pull/450) · [src/lib.rs 的改动](https://github.com/smallvec/smallvec/pull/450/files)

</details>

<details>
<summary>Zed · <code>OpenPathDelegate</code> 的候选项去重</summary>

Windows 下添加 Python 虚拟环境时，输入 <code>C:\</code>，反复删除、补回末尾的反斜杠。当前目录会多次出现在候选列表中。

在 `open_path_prompt.rs` 中，`should_prepend_with_current_dir` 只决定当前目录是否应该置顶。当 `new_entries` 已经包含该路径时，再执行 `insert(0, …)` 就会产生重复项。

```rust
let current_dir_in_new_entries = new_entries
    .iter()
    .any(|entry| &entry.path.string == current_dir);
```

我在插入前增加了 `&& !current_dir_in_new_entries`。这次检查只针对当前路径，找到第一个匹配项就停止，保留其余候选项的顺序。

[修复前后录屏](https://github.com/zed-industries/zed/pull/41840) · [file_finder 的改动](https://github.com/zed-industries/zed/pull/41840/files)

</details>
