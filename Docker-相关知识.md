# Docker相关知识点

** Docker容器的本质 **
docker容器的本质是宿主机上的一个进程。
Docker通过**namespace实现了资源隔离**，**通过cgroups实现了资源限制**，通过 **写时复制机制（copy-on-write）** 实现了高效的文件操作。

1. namespace 机制提供一种资源隔离方案。

PID，IPC，Network等系统资源不再试全局性的，而是属于某个特定的Namespace.
每个namespace下的资源对于其他的namespace下的资源是透明的，不可见的。
Linux 内核实现namespace的一个主要目的就是实现轻量级虚拟化（容器）服务，在同一个namespace下的进程可以感知彼此的变化，而对外界的进程一无所知，以达到独立和隔离的目的。

2. 强大内核工具cgroups -- 通过cgroups实现了资源限制

cgroups是Linux内核提供的一种机制，这种机制可以根据需求把一系列系统任务及其子任务整合（或分隔）到按资源分等级的不同组内，从而为系统资源管理提供一个统一的框架。

cgroups是Linux的另外一个强大的内核工具，有了cgroups，不仅可以限制被namespace隔离起来的资源，还可以为资源设置权重、计算使用量、操控任务（进程或县城）启停等。说白了就是：cgroups可以限制、记录任务组所使用的物理资源（包括CPU，Memory，IO等），是构建Docker等一系列虚拟化管理工具的基石。

**参考**
> https://blog.csdn.net/u013302586/article/details/100573676?depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromBaidu-1&utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromBaidu-1