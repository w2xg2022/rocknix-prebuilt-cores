# rocknix-prebuilt-cores

预编译 [w2xg2022/rocknix](https://github.com/w2xg2022/rocknix) 的**重量级独立模拟器**（standalone emulators），供主建置**直接下载安装**，避免在云端 CI 里重新编译，节省建置时间。

## 为什么需要

ROCKNIX full build 的关键路径里，`build-aarch64-emu-standalone` 单独就 **~1h**（duckstation / flycast / ppsspp / amiberry / box64 / wine … 一大串重模拟器）。把它们拆到本仓库单独预编、发布产物，主仓库对应 `package.mk` 改成直接下载，即可把 emu-standalone 从 ~1h 砍到几分钟。

思路照搬姊妹仓库 [w2xg2022/EmuELEC-prebuilt-cores](https://github.com/w2xg2022/EmuELEC-prebuilt-cores)，但**二进位必须用 ROCKNIX 自己的工具链编译**（LibreELEC 系、glibc、RK3566 cortex-a55 flags）——EmuELEC 的产物因 libc / CPU flags 不同**不能直接用**。

## 范围（RK3566 / MD1000 起步）

- 预编重 standalone：`duckstation-sa`、`flycast-sa`、`ppsspp-sa` …（按 emu-standalone 实测耗时排序，逐个固化）
- **不含** Mali-G52 跑不动、已从 RK3566 build 移除的那批（rpcs3 / pcsx2 / vita3k / dolphin / azahar … qt6 依赖）

## 机制（待建 build-cores.yml）

用 ROCKNIX 工具链（复用 distribution-cache 的 `toolchain-tree` + `es-sysroot`）单独 `scripts/build <emu>:target`，打包每个 emulator 的安装产物发布为 release。主仓库 `package.mk` 改成「有预编就 `curl` 下载解包、否则回退编译」。

## 状态

仓库初建。`build-cores.yml` 与主仓库 package.mk 的下载改造**待实作**。
