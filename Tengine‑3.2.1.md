[English](https://github.com/alibaba/tengine/releases/tag/3.2.1) | 简体中文

Tengine 3.2.1 将 nginx 核心从 1.31.10 升至 1.31.11，xquic 基线从 v1.9.8 升至 v1.9.9。这是一个维护与安全版本：核心升级带来五项 CVE 修复，并修复了构建与 XQUIC/XUDP 监听方面的缺陷。发行版软件包和容器构建均包含 Tongsuo（NTLS/TLCP）、xquic（HTTP/3）和 OpenResty Lua 运行环境。本文覆盖自 **3.2.0** 以来的变更。

## 构建记录

以下为 2026 年 12 月 11 日核验的构建结果。标签内变更日志记载的日期为 2026 年 12 月 10 日。

| 项目 | 核对结果 |
| :--- | :--- |
| 源&#8288;码 | 两条工作流均基于 `3.2.1` 标签构建，对应提交为 [`87eb39d1c`](https://github.com/alibaba/tengine/commit/87eb39d1c5f85e0d3793e7744dd1728aae9fa83d)，即 PR #2151 合入 `master` 的提交。 |
| [软&#8288;件&#8288;包&#8288;构&#8288;建](https://github.com/alibaba/tengine/actions/runs/48738228625) | 82 项任务全部成功：1 项准备任务、40 项打包任务、40 项安装及重复 HTTP/3 和 HTTPS 握手验证，以及 1 项 Release 任务。工作流产出 184 个软件包及 6 个校验、签名和公钥文件。`RELEASE_DRAFT=true` 期间，Release 以**草稿**形式创建。 |
| [容&#8288;器&#8288;镜&#8288;像&#8288;构&#8288;建](https://github.com/alibaba/tengine/actions/runs/48738228620) | Debian 和 Alpine 镜像均通过 amd64、arm64 本地验证。由于 `push=false`，工作流跳过了按摘要推送、远端验证和清单发布。**这次运行没有发布镜像，也没有更新浮动标签。** |
| [镜&#8288;像&#8288;发&#8288;布](https://github.com/alibaba/tengine/actions/runs/48790601757) | 草稿产物核验通过后，同一 tag 上的这次运行推送了镜像：17 项任务全部成功，版本锁定标签与浮动标签均已创建，8 项镜像拉取与运行验证全部通过。镜像已在 GHCR 上线。 |

## 依赖版本

| 组件 | 发布构建使用的版本 |
| :--- | :--- |
| nginx 核心 | 1.31.11（3.2.0 使用 1.31.10） |
| Tongsuo | 8.5.0，基于 OpenSSL 3.5.4（自 3.2.0 起未变） |
| xquic | v1.9.9；Tengine 模块兼容 v1.8.0 至 v1.9.9 的 API |
| ngx_http_lua_module | 0.10.29，支持 PCRE2 |
| LuaJIT / lua-resty-core | OpenResty luajit2 v2.1-20260724 / lua-resty-core v0.1.32 |

[锁定的依赖版本](https://github.com/alibaba/tengine/blob/3.2.1/packages/build/deps.env)适用于软件包和容器的构建配方，不适用于基础源码构建。这些配方静态链接 Tongsuo，因此升级系统 OpenSSL 不会更新这些产物中的 TLS 实现。xquic 库中的功能也不一定通过 Tengine 对外提供。

## 自 3.2.0 以来的变化

| 范围 | 变更 | 合并请求 |
| :--- | :--- | :--- |
| 核&#8288;心&#8288;与&#8288;安&#8288;全 | nginx 从 1.31.10 升至 1.31.11，保留 Tengine 自定义模块。核心升级带来 CVE&#8288;-2026&#8288;-&#8288;137663、CVE&#8288;-2026&#8288;-&#8288;141128、CVE&#8288;-2026&#8288;-&#8288;141132、CVE&#8288;-2026&#8288;-&#8288;141133 和 CVE&#8288;-2026&#8288;-&#8288;141138 的修复。 | [#2151](https://github.com/alibaba/tengine/pull/2151) |
| Q&#8288;U&#8288;I&#8288;C&#8288;依&#8288;赖 | 软件包与 CI 锁定的 xquic 基线从 v1.9.8 升至 v1.9.9，仍处于模块支持的同一代引擎级 CID 与连接设置接口范围内，模块源码无改动。 | [#2151](https://github.com/alibaba/tengine/pull/2151) |
| 软&#8288;件&#8288;包&#8288;与&#8288;构&#8288;建 | 以 `--with-pcre`、`--with-zlib` 指定源码目录构建时，PCRE 与 zlib 现在生成位置无关代码，修复默认启用 PIE 的工具链下的链接失败。分块编码排空复用测试不再出现探测时序竞态。 | [#2148](https://github.com/alibaba/tengine/pull/2148) |
| X&#8288;Q&#8288;U&#8288;I&#8288;C&#8288;/&#8288;X&#8288;U&#8288;D&#8288;P&#8288;监&#8288;听 | 多个虚拟服务器在同一 address:port 上启用 XQUIC 或 XUDP 时，不再误报 "protocol options redefined" 告警；原因是监听协议位域过窄，截断了 XQUIC 与 XUDP 协议位。 | [#2149](https://github.com/alibaba/tengine/pull/2149) |
| 文&#8288;档 | 更新双语变更日志、贡献者署名、README、模块兼容表与打包脚本中的 3.2.1 版本号。 | [#2151](https://github.com/alibaba/tengine/pull/2151) |

## 安全与可靠性

Tengine 标签内的 3.2.1 变更日志列出 **5 个不同的 CVE 编号**，全部继承自 nginx 1.31.11。每项修复的说明和署名见[该版本的英文变更日志](https://github.com/alibaba/tengine/blob/3.2.1/CHANGES.te)。

| C&#8288;V&#8288;E | 3.2.1 记录的修复 |
| :--- | :--- |
| CVE&#8288;-2026&#8288;-&#8288;137663 | 丢弃请求体期间创建子请求导致的释放后使用。 |
| CVE&#8288;-2026&#8288;-&#8288;141128 | 使用 TLSv1.3 时，连接带着未完成的写操作进入 keepalive 状态导致的段错误。 |
| CVE&#8288;-2026&#8288;-&#8288;141132 | 启用 `underscores_in_headers` 时，向 FastCGI、SCGI 或 uwsgi 后端代理特制请求导致的缓冲区溢出。 |
| CVE&#8288;-2026&#8288;-&#8288;141133 | `root` 或 `alias` 使用的变量可能含空字符时，通过 `$document_root` 泄露未初始化内存。感谢 memN0ps（Palo Alto Networks Unit 42）。 |
| CVE&#8288;-2026&#8288;-&#8288;141138 | `ngx_http_mp4_module` 处理特制 mp4 文件时的缓冲区溢出。 |

上游 1.31.11 变更日志还列出 **CVE&#8288;-2026&#8288;-&#8288;141135**（HTTP/3 配合 OCSP stapling 或 `ssl_ocsp` 时的释放后使用）。该编号仅影响 nginx 原生 HTTP/3 实现，Tengine 未构建该协议栈，**不受影响**。

## 缺陷修复

* 同步 nginx 1.31.11 的若干修复（lianglli）：
  * `root` 指令求值为空时，请求不再被错误处理。
  * HTTP/2 流量控制：`INITIAL_WINDOW_SIZE` 增量超出流窗口上限时，现在按连接错误（`FLOW_CTRL_ERROR`）处理，而不是逐个重置流。
  * 使用 3.5.0 之前的 OpenSSL 且尚未建立会话时，`$ssl_curve` 变量不再导致段错误。
  * 邮件代理模块 Auth-Wait 期间 `worker_shutdown_timeout` 现在能够生效。
  * resolver 的修复与改进，包括 DNS 名称长度校验。
* 以 `--with-pcre` 或 `--with-zlib` 指定源码目录构建时，在默认启用 PIE 的工具链下链接失败；随源码构建的 PCRE 与 zlib 库现在生成位置无关代码（lianglli）。
* 多个虚拟服务器在同一 address:port 上启用 XQUIC 或 XUDP 时误报 "protocol options redefined" 告警：监听协议位域过窄，截断了 XQUIC 与 XUDP 协议位（iczero）。

## 从 3.2.0 升级

1. **无需修改配置。** 3.2.1 可直接替换 3.2.0；本版本没有新增、移除或变更任何指令。
2. **留意更严格的 HTTP/2 流控处理。** 违反流窗口上限的客户端现在会收到连接错误（GOAWAY 携带 `FLOW_CTRL_ERROR`），而不是按流重置；监控中此类客户端的连接级错误可能增多。
3. **一起重建两份 TLS 库。** Tengine 和 `libxquic.so` 必须使用相同版本的 Tongsuo，且都以 `no-threads` 配置构建。不要复用修复前的依赖缓存；锁定的 xquic 基线现为 v1.9.9。详见 [TLS 构建安全说明](https://github.com/alibaba/tengine/blob/3.2.1/packages/build/README.md#tls-build-safety)。
4. **随源码构建 PCRE/zlib 在加固工具链下可正常链接。** `--with-pcre` 与 `--with-zlib` 源码构建现在生成位置无关代码，修复默认启用 PIE 的工具链下的 `R_X86_64_32S` 重定位错误。
5. **XQUIC/XUDP 监听告警已消除。** 多个服务器在同一 address:port 上启用 XQUIC 或 XUDP 时，不再发出误报的 "protocol options redefined" 告警。

**可选模块：** 默认打包配方不开启 Control API（`--with-control-api`，通过 `-L` 指定监听地址）、JSON（`--with-http_json_module`）、Zstd 或 GeoIP。可选的 CONNECT 隧道模块与 Tengine 的 proxy-connect 模块需在构建时二选一。仅运行 `./configure` 不会得到与发行版软件包相同的功能集，详见[构建指南](https://github.com/alibaba/tengine/blob/3.2.1/packages/build/README.md)。

## 软件包与容器镜像

以下 20 个发行版目标均已构建 x86_64/amd64 和 aarch64/arm64 两种架构的软件包。下表统计包含子包、调试包和源码 RPM，并非全部都是服务端主包。

| 格式 | 发行版标识 | 附件数量 |
| :--- | :--- | :--- |
| RPM | `el7`、`el8`、`el9`、`el10`、`an8`、`an23`、`oe2203`、`oe2403`、`sles15`、`sles16` | 96 个 `.rpm` |
| DEB | `bullseye`、`bookworm`、`trixie`、`jammy`、`noble`、`resolute` | 36 个 `.deb`、12 个 `.ddeb` |
| APK | `alpine321`、`alpine322`、`alpine323`、`alpine324` | 40 个 `.apk` |

公开发布后，从 [3.2.1 发布页](https://github.com/alibaba/tengine/releases/tag/3.2.1)下载与发行版和架构匹配的软件包，并按下一节说明校验。以下命令仅用于安装**已下载且校验通过**的软件包；以管理员权限执行适合当前系统的一条即可：

```sh
# EL9, x86_64
dnf install ./tengine-3.2.1-20261211083126.el9.x86_64.rpm
# Debian 12, amd64
apt install ./tengine_3.2.1-20261211083126.bookworm_amd64.deb
# Alpine 3.24, x86_64; install the trusted APK key first
apk add ./tengine-3.2.1_p20261211083126-r0.alpine324.x86_64.apk
```

Perl 模块使用独立软件包 `tengine-module-perl`（Alpine 上为 `tengine-mod-perl`）。安装后，在主配置上下文中从模块目录加载 `ngx_http_perl_module.so`；RHEL 系列的模块目录为 `/usr/lib64/tengine/modules`。容器的 `-perl` 变体默认加载该模块，基础镜像不包含它。调试符号单独打包为 `-debuginfo` / `-debugsource`、`-dbgsym` 或 `-dbg`。

镜像**已正式发布**，仓库为 `ghcr.io/alibaba/tengine`，下表每个标签均面向 amd64 和 arm64。

```sh
docker pull ghcr.io/alibaba/tengine:3.2.1
docker pull ghcr.io/alibaba/tengine:3.2.1-alpine
```

| 基础系统 | 默认标签 | Perl 标签 |
| :--- | :--- | :--- |
| Debian 13 | `3.2.1`、`3.2.1-trixie` | `3.2.1-perl`、`3.2.1-trixie-perl` |
| Alpine 3.24 | `3.2.1-alpine`、`3.2.1-alpine3.24` | `3.2.1-alpine-perl`、`3.2.1-alpine3.24-perl` |

只有正式镜像发布时才会更新 `latest`、`alpine`、`3.2` 和 `3` 等浮动标签。发布后，先核对远端镜像索引和对应架构的摘要，再按摘要固定部署版本。软件包签名不能用于验证 OCI 镜像。

## 校验下载的软件包

使用发布附件中的 GPG 公钥验证，`SHA256SUMS` 和 `SHA256SUMS.debug` 的分离式签名均有效。两份清单中的 184 个文件名及其 SHA-256 摘要均与 GitHub 附件元数据一致。该结果**不能**证明公钥持有者的身份，也不能代替对实际下载文件的校验。

1. 获取 `tengine-packaging-key.asc`，通过独立可信渠道核对完整指纹：`8F5B4D9FCA8E2BFF3E5EE95825F07CF836E3EC6A`。`gpg --show-keys --fingerprint` 只显示指纹，指纹不符时不会自动停止，需自行比对或以脚本断言。确认文件只包含一把主钥，且其完整指纹与独立可信渠道一致，再继续；签名子钥不计为额外主钥。APK 的 RSA 公钥 `tengine-packaging.rsa.pub` 不在已签名校验清单的覆盖范围内，同样须通过独立可信渠道核验。
2. 下载对应的校验清单和 `.asc` 签名，并与软件包放在同一目录。调试包使用 `SHA256SUMS.debug`。以下以 EL9 RPM 为例，在仅放有该软件包、公钥、清单和签名的目录中执行：

   ```sh
   set -e
   gpg --show-keys --fingerprint tengine-packaging-key.asc
   gpg --dearmor --output ./packaging.gpg tengine-packaging-key.asc
   gpgv --keyring ./packaging.gpg SHA256SUMS.asc SHA256SUMS
   pkg=tengine-3.2.1-20261211083126.el9.x86_64.rpm
   awk -v f="$pkg" '$2 == f' SHA256SUMS | sha256sum -c -
   ```

3. 对于 RPM，使用 `rpm --import tengine-packaging-key.asc` 导入已核实的公钥，再运行 `rpm --checksig "$pkg"`。对于 APK，先核实独立的 RSA 公钥 `tengine-packaging.rsa.pub`，再将其放入 `/etc/apk/keys/`；不要跳过 `apk` 的签名检查。DEB/`.ddeb` 不含包内发布签名，请使用已验签的校验清单验证文件。

**EL7 兼容性说明：** EL7 软件包由该发行版较老的 rpmbuild 构建。很新的 RPM 验证器（如 RPM 6.x）对两个 EL7 服务端主包执行 `rpm --checksig` 会返回非零：其期望的现代头部与载荷摘要缺失，但 RSA/SHA512 签名本身校验通过，整文件 SHA-256 也与已签名清单一致。请在 EL7 原生 RPM 环境验签，或改用已签名的 `SHA256SUMS` 清单校验；不要跳过校验。

## 完整变更

[3.2.0 至 3.2.1 的完整比较](https://github.com/alibaba/tengine/compare/3.2.0...3.2.1)包含 9 个提交。[英文变更日志](https://github.com/alibaba/tengine/blob/3.2.1/CHANGES.te)与[中文变更日志](https://github.com/alibaba/tengine/blob/3.2.1/CHANGES.cn)各有 6 个分组条目：1 项安全、3 项修复和 2 项行为或构建变更。这是条目数，不是独立漏洞数。

## 致谢与新贡献者

感谢 [@lianglli](https://github.com/lianglli) 和 [@iczero](https://github.com/iczero)。[@memN0ps](https://github.com/memN0ps)（Palo Alto Networks Unit 42）向上游报告了 CVE&#8288;-2026&#8288;-&#8288;141133。各项贡献的署名见标签内变更日志，另见 [AUTHORS.te](https://github.com/alibaba/tengine/blob/3.2.1/AUTHORS.te) 和 [THANKS.te](https://github.com/alibaba/tengine/blob/3.2.1/THANKS.te)。

* [@iczero](https://github.com/iczero) 通过 https://github.com/alibaba/tengine/pull/2149 完成首次贡献