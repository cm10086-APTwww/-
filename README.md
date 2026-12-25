Xinux
一套从零手写、不基于 Linux 内核的 x86_64 操作系统。 自带内核、安全模型、启动验证、驱动框架、图形桌面和中文用户界面 —— 在 QEMU 里真实引导，串口打印 XINUX: boot ok。

status arch lang checks docs

目录
这是什么
现在能跑什么
快速开始
架构总览
启动流程
安全模型
目录结构
验证与测试
已知限制
路线图
设计文档
第三方代码与许可
这是什么
Xinux 是一套独立操作系统，不是 Linux 的发行版，也不是「套壳」。

不基于 Linux 内核，不依赖任何 Linux 发行版即可启动
不追求 POSIX 兼容：系统调用、IPC、权限模型都是自己定义的
内核是 C11 freestanding + 汇编，安全敏感模块用 Rust no_std，用户态 C++20
默认拒绝是硬编码的语义，不是配置项
中文是源语言：文案与代码同源维护，缺翻译回落中文而非空白
它不是：一个能日常使用的桌面系统、一个通过安全认证的内核、一个兼容 Linux 驱动的平台。距离这些还很远，下面的「已知限制」写得很直白。

为什么写它
主流内核的很多结构性问题（fd 复用、审计默认关闭、驱动全在内核态、容器残留靠人肉排查）是历史包袱，改不动。Xinux 把这些问题在第一天就写进架构：句柄带世代号、能力账本默认开启、驱动分三档信任级、沙箱销毁后强制交叉核查。这些点见 安全模型 与 spec/91-反超路线-BeyondLinux.md。

现在能跑什么
能力	状态	说明
x86_64 真实引导	✅	ISO（ISOLINUX + mboot.c32）与 -kernel 两种方式
内存管理	✅	伙伴分配器，order 0–10，页池 + 域归属表
异常与中断	✅	IDT 16 个向量，#PF 被真实接管并恢复
调度器	✅	内核线程真实切换、让出、退出回主线程
能力句柄	✅	槽位 + 世代号，撤销即时生效
域隔离	✅	跨域共享需显式授权
加密状态账本	✅	AB-SSL，SHA-384 哈希链
文件系统	✅	VFS + littlefs 后端
驱动框架	✅	XDK，内置驱动 + virtio-blk
用户态	✅	ring0 → ring3 → int 0x80 → 回内核全链路
ELF 装载	✅	恒等映射装载真实 ELF 并执行
图形显示	✅	Bochs VBE 1024×768 @32bpp，帧缓冲直写
桌面 / 窗口	✅	窗口管理器（层序 / 聚焦 / 拖动）、任务栏、图标
中文显示	✅	24×24 点阵，457 字子集，UTF-8 解码
网络协议栈	⚠️	仅初始化，数据通路未接 virtio-net
鼠标输入	⚠️	键盘为轮询；鼠标驱动未实现
多核 SMP	⚠️	AP 能唤醒到 trampoline，保护模式后卡住
i686 / aarch64 / riscv64	⏳	代码与链接脚本就位，交叉工具链未建
真实启动输出
以下为 QEMU 串口原始输出，非模拟：

  ██   ██ ██ ███    ██ ██   ██ ██   ██
   ██ ██  ██ ████   ██ ██   ██  ██ ██
    ███   ██ ██ ██  ██ ██   ██   ███
   ██ ██  ██ ██  ██ ██ ██   ██  ██ ██
  ██   ██ ██ ██   ████  █████  ██   ██

            Xinux 0.1  (draft)
  ────────────────────────────────────────────────

  [ OK ] hardware abstraction layer
  [ OK ] cpu and timers ready: 100 Hz
  [ OK ] memory
  [ OK ] exception and irq vectors installed
  [ OK ] security domains established
  [ OK ] encrypted state ledger engaged
  [ OK ] capabilities and access control ready
  [ OK ] inter-process communication ready
  [ OK ] system call entry ready
  [ OK ] file system mounted
  [ OK ] device drivers bound: 2
  [ OK ] network stack ready
  [ OK ] sandbox services ready
  [ OK ] scheduler and kernel threads
  [ OK ] language: zh-Hans-CN
  [ OK ] legal terms loaded
  [ OK ] subsystem self-test: 92 checks

  boot complete

XINUX: boot ok
桌面长什么样
1024×768、无 GPU、纯软件绘制。视觉走「深色底 + 8px 网格 + 留白 + 一个琥珀强调色」，不堆渐变和发光。

 ┌──────────────────────────────────────────────┐
 │  XINUX                        ● system  ok   │  顶部条 56px
 ├──────────────────────────────────────────────┤
 │                                              │
 │    XINUX 0.1                                 │
 │    System ready                              │
 │                                              │
 │    ┌──────┐  ┌──────┐  ┌──────┐              │  功能卡
 │    │ CPU  │  │ MEM  │  │ FS   │              │
 │    └──────┘  └──────┘  └──────┘              │
 │                                              │
 ├──────────────────────────────────────────────┤
 │  boot ok · 92 checks · ring3 ok              │  状态条
 └──────────────────────────────────────────────┘
建议在仓库里放 docs/screenshots/desktop.png（QEMU -display gtk -vga std 截图），本文件此处不放占位图。

快速开始
环境要求
Linux x86_64 主机（或 WSL2）
qemu-system-x86_64、xorriso、mtools、mtools/syslinux（isolinux.bin、mboot.c32）
交叉工具链 x86_64-xinux-elf-gcc（可从源码自建，见下）
自建交叉工具链
cd xinux
./tools/build-toolchain.sh          # binutils + gcc + 依赖，耗时较长
# 也可只重建 gcc
./tools/build-gcc-only.sh
默认安装到 sysroot/，构建脚本通过 SYSROOT 环境变量定位。已有 x86_64-elf-gcc 时可改 tools/build.sh 中的 TRIPLE。

构建与运行
# 一键：构建 → 布局校验 → 打包 ISO → QEMU 启动 → 断言
./tools/check.sh x86_64
# 期望输出：[check] x86_64 通过

# 分步
./tools/build.sh x86_64
./tools/mkiso.sh x86_64

# 直接以 ELF 启动，看串口
qemu-system-x86_64 -kernel build/x86_64/xinux.elf \
    -m 256M -display none -serial stdio -no-reboot

# 看图形桌面
qemu-system-x86_64 -kernel build/x86_64/xinux.elf \
    -m 256M -display gtk -vga std
测试
./tools/test.sh        # 全量：C 单测 + C++ 用户态 + 主机侧联调
./tools/unit.sh        # 仅 L0
./tools/uitest.sh      # 仅 L0'
./tools/hosttest.sh    # 仅 L1
架构总览
        应用程序 / XBrowser / 开发工具
                    │
            用户空间运行时（C++20）
                    │
      桌面环境 / 图形 / 网络 / 音频
                    │
          系统服务与 IPC 层
                    │
      XAC / AB / XRS / XOS / AshWatch
                    │
            Xinux Kernel Core
                    │
             XHAL / XDK / 硬件
                    │
             CPU / 内存 / 设备
启动侧由 XBA（引导架构）、LBV（行式启动验证）、XRE（独立恢复环境）建立可信执行环境；XCA/XKMS 提供密码学与密钥生命周期；AB-SSL 记录关键安全状态。

主要模块
前缀	名称	职责	状态
XBA	Boot Architecture	多架构引导与解锁	✅
LBV	Line-Based Verification	逐行验证启动清单（摘要 / 签名 / 行链 / 等级）	✅
XHAL	Hardware Abstraction	串口 / 中断 / MMU / 停机，四架构	✅ x86_64
XMM	Memory Manager	物理页分配、内核堆、域配额	✅
XINT	Interrupt	异常与中断统一分发、定时器	✅
XPM / XTM	Process / Thread	pid / tid 单调不复用	✅
XRS	Resource Scheduler	四类优先级 + vruntime 公平调度	✅
XSC	System Call	系统调用分派，用户指针逐字节校验	✅
XIPC	IPC	端点 / 句柄，跨域导出需授权	✅
XAC	Access Control	标签支配 + 能力匹配，跨域优先拒绝	✅
XHANDLE	Capability Handle	槽位 + 世代号，撤销即时生效	✅
AB-SSL	Secure State Ledger	SHA-384 哈希链账本 + 防回滚	✅
XVFS / XFS	Virtual File System	VFS + littlefs 后端	✅
XDK	Driver Kit	版本精确匹配、崩溃隔离、三档信任级	✅
XOS	One-Shot Sandbox	一次性沙箱，硬配额 + 状态机	✅
AshWatch	烟头看门狗	以内核真实表核查沙箱残留	✅
XNS	Network System	域级网络权限（默认 0）	⚠️ 仅初始化
XGS / XWM	Graphics / Window	帧缓冲、窗口管理、桌面外壳	✅
XENGINE	Web Engine	引擎版本校验、页面绑定沙箱	🧪 原型
XL10N	Localization	中文为基准，三级回落	✅
XLEGAL	Legal Texts	条款 / 隐私声明，同意绑定版本摘要	✅
XOOBE	Out-of-Box Experience	10 步首次开机，断电续做 + CRC	✅
启动流程
光盘 ISO → ISOLINUX → mboot.c32 → xinux.elf → 内核入口 → xinux_main
                                                          │
                                    18 个启动阶段 · 92 项自检 · boot ok
关键路径：

boot.S 建立临时栈与页表（恒等映射 1 GiB），进入长模式
xinux_main 按阶段初始化：HAL → CPU/定时器 → 内存 → 异常向量 → 域表 → 账本 → 能力 → IPC → 系统调用 → VFS → 驱动 → 网络 → 沙箱 → 调度器 → 本地化 → 法律文本
每个阶段返回失败即记录证据并按 AB 等级处置，不静默继续
自检阶段执行 92 项断言，全部通过后打印 boot complete
进入图形层，切到 ring3 用户程序，int 0x80 回内核，退出后回到主线程
安全模型
六条不是口号，每条都有对应实现和测试：

能力是 {idx, gen} 而不是小整数 槽位复用时世代 +1，旧句柄永久失效，从结构上消灭 fd 复用型 ABA 漏洞。

默认拒绝写在代码里 域间共享、能力授予、网络权限、驱动版本，任何一条缺失都是拒绝而非放行。网络策略默认值为 0，无授予即无网络，且可被单元测试直接断言。

状态账本默认开启 能力授予 / 撤销 / 域变更全部进 AB-SSL 哈希链，序号单调 + checkpoint 防回滚。开销可配置，但默认不关。

不信任自报 沙箱清理报告不参与 AshWatch 判定；仲裁器只读内核真实表；账本只用于交叉核验。

驱动分三档信任级 T0 内置 / T1 签名模块 / T2 用户态宿主，复杂驱动默认 T2；bind 失败不影响内核启动。

承诺必须可验证 隐私声明里每一条都能指到对应模块，写不出实现的承诺不写进文本。

目录结构
xinux/
├── tree/
│   ├── kernel/        内核主体（40+ 子系统，C11）
│   ├── include/       冻结接口头文件
│   ├── arch/          四架构 HAL（x86_64 / i686 / aarch64 / riscv64）
│   ├── asm/           引导、上下文切换、SMP、用户态入口（GAS）
│   ├── drivers/       驱动框架 + virtio-blk
│   ├── rust/          xac_core：Rust no_std 安全模块
│   ├── user/          XUI（C++20）+ Star Core 引擎（C）
│   └── search/        星核搜索（C）
├── third_party/       littlefs / LZ4 / xv6（仅参考）
├── tests/             单元测试与主机侧联调
├── tools/             build / mkiso / check / test / 工具链脚本
├── userland/          用户程序源码与 hello.elf
├── spec/              36 篇冻结设计文档
├── build/x86_64/      已构建产物（xinux.elf、xinux-x86_64.iso）
├── ROADMAP.md         现状、验证方式与优化路线
└── STATUS.md          某次阶段交付的工程现状快照
验证与测试
层级	内容	结果
L0	C 单元测试	495 项通过
L0'	C++ 玻璃材质 + 设计令牌	47 项通过，令牌三方一致
L1	主机侧跨子系统联调	50 项断言，曾达 XINUX: boot ok
L2	QEMU 真实引导
