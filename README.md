# JinkraTune

卡顿时自动降低模拟距离和视距，空闲后再恢复。

## 要求

Paper 1.18.2 以上（Leaf、Purpur 等同系核心也可以），Java 17 以上。

## 说明

每 10 秒看一次每刻耗时（MSPT）：

- 连续两次超过 45 毫秒就降一档：先降模拟距离（最低 4），再降视距（最低 5）。超过 60 毫秒一次降两档。
- 低于 30 毫秒保持约两分钟后，按相反顺序逐档恢复，最高到配置文件里写的值。刚恢复又卡，下次就等更久，免得来回跳。
- 只改运行中的值，不写配置文件，重启就恢复原样。

适合玩家分散跑图的生存服。大家聚在一起看表演的场合不建议装：降距离后，远处的实体会停住，远处的建筑也会看不见。

### 动态内存

用 ZGC 启动的子服，可以不重启就调整占用的内存。把目标字节数写进 `plugins/JinkraTune/heap`，插件每 3 秒读一次，改 `SoftMaxHeapSize`，调低后用不到的内存会还给系统。目标不是硬限制，真不够用时仍会超过它，直到启动参数里的 `-Xmx`。没用 ZGC 或没有这个文件时不起作用。[JMSL](https://github.com/Jinkra/JMSL) 1.2.0 以上会自动写。

### 停用

在 `plugins/JinkraTune` 里放一个名为 `off` 的空文件，就恢复原值，只上报、不调整。运行情况写在同一文件夹的 `status.json`，服务器部署器 [JMSL](https://github.com/Jinkra/JMSL) 用它显示状态。

## 安装

从 [Releases](https://github.com/Jinkra/JinkraTune/releases) 下载 `JinkraTune.jar`，放进服务器的 `plugins` 文件夹，重启。

旧名 SlattTune。换的时候删掉旧 jar，**不要两个一起装**。

## 编译

需要 JDK 25 以上。把依赖放进 `libs` 文件夹：

- `libraries`：启动过一次的 Paper 或 Leaf 1.21.11 服务端生成的依赖文件夹，整个复制过来

```powershell
powershell -ExecutionPolicy Bypass -File build.ps1 -Jdk "JDK 所在的文件夹"
```

成品是 `dist\JinkraTune.jar`。

© Made by [Jinkra](https://jinkra.slatt.cn)
