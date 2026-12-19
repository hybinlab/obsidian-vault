---
type: 学习笔记
tags: [linux]
summary: 用一次临时挂载验证为什么同一路径可以看到不同文件，并区分挂载隔离、换根和文件内容隔离。
---

Mount namespace 隔离的是**挂载视图**：进程沿某条路径走过去，会进入哪个文件系统。新空间最初继承原来的挂载布局，不会复制文件，也不会自动换根。

## 实验：同一路径，里面读到 inner，外面读到 outer

在 Bash 或 sh 中逐段执行。先在外层创建临时目录：

```bash
d=$(mktemp -d)
echo outer > "$d/marker"
sudo unshare --mount --propagation private sh -c '
  set -e
  cd /
  mount -t tmpfs tmpfs "$1"
  echo inner > "$1/marker"
  cat "$1/marker"
' sh "$d"
cat "$d/marker"
rm -- "$d/marker" && rmdir -- "$d"
```

第一次读到 inner，因为子进程在那个目录挂上了一块空的 tmpfs，写入的是新文件系统。第二次读到 outer，因为外层没有这次挂载。原文件只是被内层挂载暂时遮住，没有被覆盖。**如果省去 mount，直接写原文件，外层就会看到修改。**

关联：[[Linux Namespace（命名空间）]]；[[PID Namespace]] 中的 --mount-proc 就用到了独立的挂载视图。 分层合并目录则见 [[联合文件系统与 OverlayFS]]。

## 参考资料

- [mount_namespaces(7)：挂载视图与传播](https://man7.org/linux/man-pages/man7/mount_namespaces.7.html)
