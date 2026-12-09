---
tags:
  - linux
  - 进程管理
type: 学习笔记
---
# 进程优先级：`PRI` 与 `NI`

`PRI`（priority，优先级）是 `ps -l` 中的调度相关优先级。具体数值的计算和显示会受调度策略及 `ps` 实现影响，不宜只凭它跨系统比较。

`NI`（nice 值）通常在 **-20 到 19** 之间，默认是 `0`。对普通进程来说，**NI 越小，越受调度器优待；NI 越大，越“客气”地让出 CPU**。NI 是影响调度优先级的一个因素，不是 PRI 的通用同义词。

降低新启动的后台任务的优先倾向：

```bash
nice -n 10 tar -czf backup.tar.gz data/
```

查看或调整已有进程的 NI：

```bash
ps -o pid,pri,ni,cmd -p PID
renice 10 -p PID
```

记忆：**NI 越大越“客气”，越少抢 CPU；PRI 的具体数字要结合系统和调度策略看。**


## 参考资料

- [nice(1) 手册](https://man7.org/linux/man-pages/man1/nice.1.html)
- [setpriority(2) 手册](https://man7.org/linux/man-pages/man2/setpriority.2.html)
