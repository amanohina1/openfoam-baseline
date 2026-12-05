# OpenFOAM v2606 `simpleFoam` —— ARM HPC 性能优化工作区

> 本文只描述技术内容，不含任何赛事、主办方或厂商背景信息，可安全对外分享。
> 背景资料单独放在 `contests.md`（本地私用，不要随代码外发）。

这个仓库是 `simpleFoam` 求解器的一份私有工作副本，外加一套在 **ARM（aarch64）HPC 集群**上
编译、跑基准、看结果的脚本。目标是在**不改变数值结果**（超出容差即作废）的前提下，
把一个固定算例的求解墙钟时间压下来。

---

## 1. 基准算例

| 项 | 值 |
|---|---|
| 求解器 | OpenFOAM v2606 `simpleFoam`（稳态 RANS，k-ω SST） |
| 算例 | DrivAer 轿车外流场，2100 万网格，静态网格，已预分解为 576 个分区 |
| 运行方式 | 单节点，**576 个 MPI 进程**，200 个 SIMPLE 迭代步 |
| 成绩 | 最后一条 `ExecutionTime / 200` → **秒/步**，越小越好 |
| 墙钟上限 | 整个 200 步必须在 30 分钟内跑完 |
| 正确性 | 必须跑满 `Time = 200`；**每一步** `p` 的 Final residual < `1e-8`，其余变量 < `1e-4` |

数值配置是固定的：`fvSchemes`、`fvSolution`、网格、分区方式都属于基准的一部分，不动。

## 2. 可修改范围

只允许改仓库根目录下 **`OpenFOAM-v2606/src/OpenFOAM/matrices/`** 中的实现文件，也就是线性求解器这一层。

- `OpenFOAM-v2606/src/OpenFOAM/matrices/LduMatrix/` 涵盖矩阵组装、`Amul`/`Tmul`（稀疏矩阵-向量乘）和地址映射。
- `OpenFOAM-v2606/src/OpenFOAM/matrices/LduMatrix/Solvers/` 包含 GAMG、PCG、PBiCGStab、SmoothSolver 等求解器。
- `OpenFOAM-v2606/src/OpenFOAM/matrices/LduMatrix/Preconditioners/` 和 `OpenFOAM-v2606/src/OpenFOAM/matrices/LduMatrix/Smoothers/` 分别包含预条件器和平滑器。
- 其他相关目录包括 `OpenFOAM-v2606/src/OpenFOAM/matrices/schemes/` 和 `OpenFOAM-v2606/src/OpenFOAM/matrices/tolerances/`。

硬约束：

- **函数签名不能改**。实现可以重写，接口不行。
- 应用代码（`simpleFoam-submission/simpleFoam.C` 及头文件）、算例、网格、分区、`fvSolution`、`fvSchemes`、
  任何第三方库或 MPI 库，**一律不动**。
- 官方安装目录只读。被修改的源文件按原有子目录结构拷贝到 `simpleFoam-submission/matrices/`，
  然后**编进 app**。

因为真正的实现在 `libOpenFOAM.so` 里，链接时必须带 `-Wl,--export-dynamic`
（`simpleFoam-submission/Make/options` 里已经加好）。它让 app 里的同名符号在加载时覆盖库里的版本。
**不加这个标志，代码会编译通过，但改动静默失效** —— 这是本项目最容易踩的坑。

## 3. 目录结构

```
.
├── simpleFoam-submission/          ← 交付目录（纯源码，不含任何二进制）
│   ├── Make/
│   │   ├── files                   ← 列出所有参与编译的 .C
│   │   └── options                 ← include 路径、-l 库、-Wl,--export-dynamic
│   ├── matrices/                   ← 我们对官方线性求解器代码的覆盖实现
│   │   └── lduMatrix/lduMatrix/lduMatrixATmul.C
│   ├── simpleFoam.C                ← 未修改的应用入口
│   └── *.H                         ← 未修改的应用头文件
├── push.sh                         ← 本地 → 远端（rsync over ssh，经跳板机）
├── build.sh                        ← push + 远端 wmake
├── run.sh                          ← 提交 200 步基准并等待成绩
├── pull.sh                         ← 拉回日志
├── selftest_of2.sh                 ← 远端作业脚本（环境、解算例、起 mpirun）
├── README.md                       ← 本文件
└── logs/                           ← 基准日志
```

`matrices/` 目前只有一份文件，直接来自官方源码树：

```
matrices/lduMatrix/lduMatrix/lduMatrixATmul.C   →  lduMatrix::Amul（稀疏矩阵-向量乘）
```

`Amul` 是每次迭代最热的核，所以作为第一个改造点是合理的。要加新文件，按同样方式拷进来，
并在 `Make/files` 里登记到 `simpleFoam.C` 上面。

## 4. 基线成绩

2026-11-20 实测，单节点 576 进程，官方源码未改：

| 指标 | 值 |
|---|---|
| 完成步数 | 200 / 200 |
| `ExecutionTime` | **173.18 s** |
| 成绩 | **0.866 秒/步** |
| `p` Final residual 最大值 | `9.98e-09` |
| 其他变量 Final residual 最大值 | `9.99e-05` |

日志：`logs/baseline_20261120_1626.log`

之后每一版改动都用同一个 200 步脚本重跑，和 **0.866 秒/步** 对比。

## 5. 远端环境

| 项 | 值 |
|---|---|
| 架构 | aarch64（ARMv8），计算节点支持 SVE |
| 系统 | Kylin V10（类 RHEL） |
| 节点 | 608 硬件线程 / 578 GB 内存；作业申请 576 核 / 256 GB |
| 编译器 | clang 5.2.0（基于 LLVM 19），OpenMPI 4.1.6，SVE512 数学库 |
| 调度器 | **Donau**（`dsub` / `djob` / `dnode` / `dqueue` / `dpeek`），不是 Slurm |
| 共享存储 | `/home/share`（`$HOME` 在这里），2.5 PB，dtfs 文件系统 |
| 算例位置 | 作业启动时解压到节点本地 `/tmp` |

## 6. 日常工作流

```bash
# 1. 改代码
#    simpleFoam-submission/matrices/...    （新增文件记得改 Make/files）

# 2. 编译（远端 wmake，1~2 分钟）
./build.sh          # 末尾打印 BUILD_OK 和新二进制大小

# 3. 跑基准（200 步，直接打印成绩）
./run.sh

# 4. 需要时拉回日志
./pull.sh
```

`build.sh` / `run.sh` 本质是 `ssh` + `rsync` 的薄封装，经一台跳板机访问集群
（集群只在特定网络内可路由）。远端除了 `Make/` 下的目标文件，不安装任何东西。

## 7. 环境坑（都是实际踩过的）

1. **登录节点没有 SVE。** 任何 OpenFOAM 二进制（包括原版）在登录节点执行都会 `SIGILL`。
   登录节点只用来编译，运行必须走调度器。
2. **集群 sshd 禁止 TCP 端口转发**（`AllowTcpForwarding no`）：所有 `-L` / `-D` 通道都会被
   拒绝，报 `administratively prohibited`。所以 VS Code Remote-SSH 连不上，改用 rsync 镜像；
   rsync 只需要普通会话通道，不受影响。
3. **调度器把作业壳的 CPU 亲和性钉在 16 个核上**（每个 NUMA 节点一个）。子进程继承这个掩码，
   于是 `mpirun -np 576` 直接报 *"not enough slots"*。作业脚本里先放开：
   `taskset -pc 0-607 $$`。
4. **这份 `mpirun` 不认 `--host host:N` 的槽位后缀。** 叠加第 3 条，必须设
   `OMPI_MCA_rmaps_base_oversubscribe=1` 才能真正起 576 个进程。
5. **有一台节点并行文件系统挂载坏了**：读 `/home/share` 返回 `EIO`，作业连自己的脚本都读不到
   （`exit 126`）。提交时用 `-nl <节点>` 显式点名健康节点。
6. **登录节点没有外网**，远端什么都下载不了。

## 8. 相关文档

- `contests.md` —— 背景资料（**本地私用，不要外发**，已在 `.gitignore` 中排除）
- `logs/baseline_20261120_1626.log` —— 200 步完整求解器输出
- `results/baseline_20261120_1626.log` —— 同上，作为归档证据入库
- `CONTRIBUTING.md` —— 三人协作规范（分支、PR 门禁、基准流程）
- `ONBOARDING.md` —— 新队员上手指南（配 SSH、clone、编译沙箱、提 PR）
- `RESULTS.md` —— 正式基准成绩表，按 commit 记录

## 9. 协作方式

仓库只接受 `OpenFOAM-v2606/src/OpenFOAM/` 内的优化变更。其他目录中的已跟踪文件作为基线保留。`.gitignore` 忽略范围外的新增文件，提交到 `main` 的 PR 必须通过 `OpenFOAM source scope` 检查。第 2 节中的算例与交付限制仍然适用。

**每个新的优化方向都从最新的 `origin/main` 开一个独立分支**。使用 `opt/<方向>` 命名。同一方向的后续迭代留在原分支，完成后向 `main` 提 PR。

```bash
git fetch origin
git switch -c opt/amul-prefetch origin/main
```

提交信息使用 `type(scope): summary` 格式。每次提交聚焦一个可验证的改动，标题写清动作和对象，正文按需记录动机与验证结果。

- `perf(ldu): prefetch neighbour coefficients in Amul`
- `fix(gamg): preserve residual convergence`
- `test(ldu): cover asymmetric matrix multiplication`

```
个人分支 ──PR──> main ──组长──> push.sh ──> 集群 ──> run.sh ──> RESULTS.md
```

只有组长在集群上跑 576 核作业，避免三个人共用帐号时互相覆盖工作目录和二进制。

