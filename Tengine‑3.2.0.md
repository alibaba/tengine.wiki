[English](https://github.com/alibaba/tengine/releases/tag/3.2.0) | 简体中文

Tengine 3.2.0 将 nginx 核心从 1.24.0 升至 1.31.10，把主动健康检查扩展到 TCP 后端，并支持通过 HTTP/2 代理到后端。发行版软件包和容器构建均包含 Tongsuo（NTLS/TLCP）、xquic（HTTP/3）和 OpenResty Lua 运行环境。本文覆盖自 **3.1.0** 以来的变更，并单列 **3.2.0-rc6** 之后的更新。

## 构建记录

以下为 2026 年 12 月 5 日（标签内变更日志记载的日期）核验的构建结果。

| 项目 | 核对结果 |
| :--- | :--- |
| 源&#8288;码 | 两条工作流均基于 `3.2.0` 标签构建，对应提交为 [`42db46458`](https://github.com/alibaba/tengine/commit/42db46458e57000ba51a2bb85e18b81a052cd092)，即 PR #2145 合入 `master` 的提交。 |
| [软&#8288;件&#8288;包&#8288;构&#8288;建](https://github.com/alibaba/tengine/actions/runs/47383958768) | 82 项任务全部成功：1 项准备任务、40 项打包任务、40 项安装及重复 HTTP/3 和 HTTPS 握手验证，以及 1 项 Release 任务。工作流产出 184 个软件包及 6 个校验、签名和公钥文件。 |
| [容&#8288;器&#8288;镜&#8288;像&#8288;构&#8288;建](https://github.com/alibaba/tengine/actions/runs/47383958754) | Debian 和 Alpine 镜像均通过 amd64、arm64 本地验证。由于 `push=false`，工作流跳过了按摘要推送、远端验证和清单发布。**这次运行没有发布镜像，也没有更新浮动标签。** |
| [镜&#8288;像&#8288;发&#8288;布](https://github.com/alibaba/tengine/actions/runs/47519547399) | Release 正式发布后，同一 tag 上的这次运行推送了镜像：17 项任务全部成功，版本锁定标签与浮动标签均已创建，8 项镜像拉取与运行验证全部通过。镜像已在 GHCR 上线。 |

## 依赖版本

| 组件 | 发布构建使用的版本 |
| :--- | :--- |
| nginx 核心 | 1.31.10（3.1.0 使用 1.24.0） |
| Tongsuo | 8.5.0，基于 OpenSSL 3.5.4 |
| xquic | v1.9.8；Tengine 模块兼容 v1.8.0 至 v1.9.8 的 API |
| ngx_http_lua_module | 0.10.29，支持 PCRE2 |
| LuaJIT / lua-resty-core | OpenResty luajit2 v2.1-20260724 / lua-resty-core v0.1.32 |

[锁定的依赖版本](https://github.com/alibaba/tengine/blob/3.2.0/packages/build/deps.env)适用于软件包和容器的构建配方，不适用于基础源码构建。这些配方静态链接 Tongsuo，因此升级系统 OpenSSL 不会更新这些产物中的 TLS 实现。Tengine 使用 xquic，而非 nginx 原生 QUIC 协议栈；xquic 库中的功能也不一定通过 Tengine 对外提供。

## 自 3.1.0 以来的主要变化

* **主动健康检查：** `ngx_stream_upstream_check_module` 为 stream 后端提供 `check`、`check_send`、`check_expect_response` 和 `check_shm_size`。HTTP 和 stream 共用健康检查内存区、节点索引和 `check_status` 状态页。主动探测可在客户端请求抵达前发现后端故障。
* **后端协议与负载均衡：** 使用 `--with-http_v2_module` 构建后，可配置 `proxy_http_version 2` 通过 HTTP/2 访问后端。HTTP 和 stream 新增 `least_time`；HTTP 新增原生 `sticky` 会话保持以及 `route`、`drain` 参数，原有的 Tengine session-sticky 模块仍可独立使用。IWRR 使用 O(n) 内存；随机起点初始化后，若首个候选节点可用，选点耗时为 O(1)，需要跳过不可用或已尝试的节点时，一次选择可能检查多个候选。`rr_discarded_range` 优化大型后端组的轮询；`upstream_change_no_server_status on` 将 peer 初始化失败时的响应从 500 改为 502；初始化成功后选不到存活节点是另一条本就返回 502 的路径。
* **动态后端与 Ingress：** 使用共享内存区的后端组支持 `server ... resolve`、`resolver` 和 `resolver_timeout`。Ingress 可按响应状态码切换到备用后端或重定向，`$ingress_failover_count` 记录切换次数。已部署的 Ingress 控制器镜像不会自动获得这些能力。
* **TLS 与 HTTP/3：** HTTP 和 stream 均支持仅接受 NTLS 的监听地址、证书 keyUsage 检查策略，以及读取对端 TLCP 加密证书。HTTP/3 改进了连接管理和多路复用，并将默认拥塞控制算法从 CUBIC 改为 BBR。TLS 对象可在重载时继承；面向客户端的服务端证书以及访问 proxy、gRPC、uwsgi 后端时使用的证书均支持缓存。校验后端证书时支持 IP 地址类型的主题备用名称。
* **HTTP 响应与路由：** 通过 `early_hints` 可转发代理和 gRPC 后端的 HTTP 103 Early Hints，通过 `proxy_pass_trailers` 可转发响应尾部字段。另新增 `add_header_inherit`、`add_trailer_inherit`、`geo volatile`、带条件的 location 和按条件提前读取请求体的 `client_body_early_read`。`ngx_zstd` 支持响应压缩及预压缩静态文件；`ngx_http_append_header_module` 虽然名称中含有 header，实际追加的是**响应体**内容。
* **Stream、邮件与可观测性：** 新增 stream pass 模块、stream 和 mail 的 PROXY protocol v2 输出、stream 的 `proxy_ssl_alpn`，以及 HTTP 和 stream 的可选 MaxMind DB 支持。新增时间变量包括 `$request_recv_time`、`$response_send_time`、`$server_rt`、`$upstream_first_pkg_time` 和 `$request_start_time`。另新增请求端口及 TLS 签名算法变量、后端套接字缓冲区指令（包括 `proxy_sndbuf_size` 和 `proxy_rcvbuf_size`），以及 Linux 异步日志管道缓冲区指令 `pipe_size`。
* **扩展与构建接口：** 第三方模块可用 `ngx_http_upstream_rbtree_lookup()` 按名称查找后端组，也可使用 `mod_common` 的共享内存前缀树和数学辅助函数。其他变更包括表单 URL 编解码、`X-Accel-Redirect` 保留 `$request_method` 所见的原始方法名，以及 `--with-http_dup_host` 和 `--with-xquic-rpath` 构建选项。GPL 派生的 hlist 实现已替换为 `ngx_queue`，并规范了版权头。CI 使用 GCC 15 和 Clang 21 检查编译告警，并要求完整功能集构建通过。

## 自 3.2.0-rc6 以来的变化

| 范围 | 变更 | 合并请求 |
| :--- | :--- | :--- |
| 核&#8288;心&#8288;与&#8288;&nbsp;&#8288;T&#8288;L&#8288;S&#8288;&nbsp;&#8288;日&#8288;志 | nginx 从 1.31.9 升至 1.31.10，修复未发送数据时反复投递写事件的问题。`ssl_handshake_error_log_level` 可调整 HTTP 和 stream 中常见客户端握手错误的日志级别；握手错误日志记录客户端 SNI，握手后的错误仍沿用原级别。 | [#2136](https://github.com/alibaba/tengine/pull/2136)、[#2134](https://github.com/alibaba/tengine/pull/2134) |
| N&#8288;T&#8288;L&#8288;S&#8288;/&#8288;T&#8288;L&#8288;C&#8288;P | 新增仅接受 NTLS 的监听模式、keyUsage 检查开关，以及 `$ssl_client_enc_cert`、`$ssl_client_raw_enc_cert`。连接使用 SNI 选中的虚拟服务器策略，显式 NTLS 配置优先于 `system_default`。 | [#2132](https://github.com/alibaba/tengine/pull/2132) |
| 负&#8288;载&#8288;均&#8288;衡 | 随机和一致性哈希算法均跳过被主动健康检查标记为不可用的节点。 | [#2016](https://github.com/alibaba/tengine/pull/2016) |
| 软&#8288;件&#8288;包&#8288;与&#8288;构&#8288;建 | 统一两份 Tongsuo 的构建配置，避免 HTTP/3 工作进程挂起，并拒绝复用修复前的缓存。RPM 补齐 openEuler 和 SLES 所需的运行时库依赖；CI 在 apt 下载依赖失败时重试。 | [#2141](https://github.com/alibaba/tengine/pull/2141)、[#2142](https://github.com/alibaba/tengine/pull/2142)、[#2139](https://github.com/alibaba/tengine/pull/2139) |
| 文&#8288;档 | 更新双语变更日志、贡献者署名、安装说明、源码构建指南和 TLS 构建注意事项。 | [#2137](https://github.com/alibaba/tengine/pull/2137)、[#2138](https://github.com/alibaba/tengine/pull/2138)、[#2143](https://github.com/alibaba/tengine/pull/2143)、[#2144](https://github.com/alibaba/tengine/pull/2144)、[#2145](https://github.com/alibaba/tengine/pull/2145) |

## 安全与可靠性

Tengine 标签内的 3.2.0 变更日志列出 **35 个不同的 CVE 编号**。下表按影响范围归类；每项修复的说明和署名见[该版本的中文变更日志](https://github.com/alibaba/tengine/blob/3.2.0/CHANGES.cn)。

| 范围 | 3.2.0 记录的修复 |
| :--- | :--- |
| T&#8288;L&#8288;S&#8288;&nbsp;&#8288;写&#8288;事&#8288;件&#8288;与&#8288;请&#8288;求&#8288;生&#8288;命&#8288;周&#8288;期 | CVE-2026-132779 修复写操作无进展时 CPU 占用过高的问题，涉及 `ssl_early_data` 和 TLS 后端等场景。CVE-2026-118899、CVE-2026-97205 分别涉及通过 SSL 读取请求体和请求生命周期。 |
| H&#8288;T&#8288;T&#8288;P&#8288;&nbsp;&#8288;头&#8288;字&#8288;段&#8288;与&#8288;协&#8288;议 | CVE-2026-49975 限制每个请求的头字段数量，以缓解 HTTP/2 和 HTTP/3 的 HPACK/QPACK 头字段放大；该数量限制也适用于 HTTP/1。CVE-2026-123007、CVE-2026-123633 涉及 HTTP/2 流量控制和连接资源耗尽；CVE-2026-42055、CVE-2026-42926 涉及 HTTP/2 或 gRPC 后端代理。 |
| T&#8288;L&#8288;S&#8288;、&#8288;D&#8288;N&#8288;S&#8288;&nbsp;&#8288;与&#8288;&nbsp;&#8288;S&#8288;N&#8288;I | CVE-2026-97629、CVE-2026-123640、CVE-2026-120967、CVE-2026-123634、CVE-2026-120993、CVE-2026-28755、CVE-2026-40701、CVE-2026-1642。 |
| 路&#8288;径&#8288;、&#8288;脚&#8288;本&#8288;与&#8288;子&#8288;请&#8288;求 | CVE-2026-93479、CVE-2026-15176、CVE-2026-125283、CVE-2026-42533、CVE-2026-60005、CVE-2026-56434、CVE-2026-9256、CVE-2026-42945、CVE-2026-27654。 |
| 字&#8288;符&#8288;集&#8288;、&#8288;S&#8288;C&#8288;G&#8288;I&#8288;/&#8288;u&#8288;w&#8288;s&#8288;g&#8288;i&#8288;&nbsp;&#8288;与&#8288;&nbsp;&#8288;M&#8288;P&#8288;4&#8288;&nbsp;&#8288;解&#8288;析 | CVE-2026-48142、CVE-2026-42934、CVE-2026-42946、CVE-2026-27784、CVE-2026-32647、CVE-2024-7347。 |
| 邮&#8288;件 | CVE-2026-113425、CVE-2026-27651、CVE-2026-28753、CVE-2025-53859。 |

此外，[上游核心变更记录](https://github.com/alibaba/tengine/blob/3.2.0/CHANGES)列出了 **CVE-2025-23419**，涉及 TLS 1.3 会话跨 SNI 虚拟主机恢复。此版本在早期 ClientHello 回调中选择虚拟服务器，并包含[非 Ingress 构建的 HTTP 回调注册修复](https://github.com/alibaba/tengine/commit/522e006b3)。该编号**不计入**上述 35 项。nginx 原生 QUIC 实现的修复也不能作为 xquic 已修复相同问题的依据。

其他与运行维护有关的修复：

* 健康检查可在重载失败后继续正常工作；共享内存区容量同时考虑 HTTP 和 stream，重载时按节点而非地址继承状态。动态 DNS 更新保留节点顺序，不再导致轮询选择出错。Unix 套接字后端与 `check port=` 配合时能正确报告故障；HTTP 健康检查先读完响应体，再复用连接。
* Dubbo Hessian2 解码器修复了越界读取、类型混淆、重复释放、嵌套过深、解码死循环和拒绝响应时的内存泄漏。`ngx_multi_upstream_module` 关闭连接时不再访问已释放的内存池。gRPC 模块使用 `grpc_buffer_size` 限制后端响应头字段大小。
* TLS 修复包括按 SNI 选择协议、stream 虚拟服务器名称查找，以及客户端证书 OCSP 校验。HTTP/2 和 HTTP/3 响应现在遵循 `server_tag`；HTTP/3 还修正了 `$ssl_handshake_time` 和请求结束处理，并在工作进程无法读取会话票据密钥时发出警告。Lua 模块修复了 `ngx.location.capture` 返回 504 的问题。

## 从 3.1.0 升级

1. **确认实际提供服务的二进制文件。** 源码安装的默认前缀变为 `/usr/local/tengine`，其中包含 `sbin/tengine`、`conf/tengine.conf` 和 `logs/tengine.pid`。`make install` 不会替换 `/usr/local/nginx` 下的旧安装。停用旧版本前，请先更新服务单元、启动脚本和日志轮转配置。要保留旧布局，请显式指定 `--prefix`、`--sbin-path`、`--conf-path` 和 `--pid-path`，参见[旧安装路径说明](https://github.com/alibaba/tengine/blob/3.2.0/packages/build/README.md#legacy-source-installation-paths)。发行版软件包和镜像仍使用 `/usr/sbin/tengine` 和 `/etc/tengine/tengine.conf`。
2. **核对 TLS 与 HTTP 配置。** 使用现代 TLS 库时，默认启用 TLS 1.2 和 1.3，不再默认启用 TLS 1.0 和 1.1。将 `ssl on` 替换为 `listen ... ssl`；使用虚拟服务器级的 `http2` 指令。HTTP/2 已移除服务端推送，优先级机制从 RFC 7540 改为 RFC 9218。`proxy_http_version` 默认值改为 `1.1`；发布构建使用 Tengine 的后端连接复用模块，而不是 nginx 的隐式连接复用机制。
3. **重载前检查证书。** XQUIC 不再使用默认的 `./server.crt` 或 `./server.key`。必须显式指定两条路径；相对路径以配置目录为基准，工作进程账号须有读取权限。Tongsuo 8.5.0 默认按 GB/T 20518 检查 keyUsage，迁移前应核对签名、加密两张证书。`ssl_ntls_cert_key_usage_check` 控制这项检查。启用 `ssl_force_ntls on` 时，必须启用 NTLS，且该虚拟服务器必须是其每个 SSL 监听地址的默认服务器。详见 [NTLS 指南](https://github.com/alibaba/tengine/blob/3.2.0/modules/ngx_tongsuo_ntls/README.md)。
4. **一起重建两份 TLS 库。** Tengine 和 `libxquic.so` 必须使用相同版本的 Tongsuo，且都以 `no-threads` 配置构建。Tengine 自身的 `--with-threads` 控制工作线程池，与 TLS 库的线程配置无关。不要复用修复前的依赖缓存。详见 [TLS 构建安全说明](https://github.com/alibaba/tengine/blob/3.2.0/packages/build/README.md#tls-build-safety)。
5. **测试更严格的默认行为。** 无冒号的头字段、开销过大的分块编码、非法 HTTP/2 头字段以及为零的 `proxy_buffer_size` 均会被拒绝；`proxy_sndbuf_size` 与 `proxy_rcvbuf_size` 接受 0，表示不覆盖系统套接字设置。`working_directory` 的相对路径以安装前缀为基准，且必须指向已存在的目录。XSLT 外部 XML 实体和 TLS 1.3 证书压缩需分别通过 `xml_external_entities` 和 `ssl_certificate_compression` 显式开启。未收到 `close_notify` 的 TLS 连接重置不再视为正常关闭。

**可选模块：** 默认打包配方不开启 Control API（`--with-control-api`，通过 `-L` 指定监听地址）、JSON（`--with-http_json_module`）、Zstd 或 GeoIP。可选的 CONNECT 隧道模块与 Tengine 的 proxy-connect 模块需在构建时二选一。仅运行 `./configure` 不会得到与发行版软件包相同的功能集，详见[构建指南](https://github.com/alibaba/tengine/blob/3.2.0/packages/build/README.md)。

## 软件包与容器镜像

以下 20 个发行版目标均已构建 x86_64/amd64 和 aarch64/arm64 两种架构的软件包。下表统计包含子包、调试包和源码 RPM，并非全部都是服务端主包。

| 格式 | 发行版标识 | 附件数量 |
| :--- | :--- | :--- |
| RPM | `el7`、`el8`、`el9`、`el10`、`an8`、`an23`、`oe2203`、`oe2403`、`sles15`、`sles16` | 96 个 `.rpm` |
| DEB | `bullseye`、`bookworm`、`trixie`、`jammy`、`noble`、`resolute` | 36 个 `.deb`、12 个 `.ddeb` |
| APK | `alpine321`、`alpine322`、`alpine323`、`alpine324` | 40 个 `.apk` |

公开发布后，从 [3.2.0 发布页](https://github.com/alibaba/tengine/releases/tag/3.2.0)下载与发行版和架构匹配的软件包，并按下一节说明校验。以下命令仅用于安装**已下载且校验通过**的软件包；以管理员权限执行适合当前系统的一条即可：

```sh
# EL9, x86_64
dnf install ./tengine-3.2.0-20261204172214.el9.x86_64.rpm
# Debian 12, amd64
apt install ./tengine_3.2.0-20261204172214.bookworm_amd64.deb
# Alpine 3.24, x86_64; install the trusted APK key first
apk add ./tengine-3.2.0_p20261204172214-r0.alpine324.x86_64.apk
```

Perl 模块使用独立软件包 `tengine-module-perl`（Alpine 上为 `tengine-mod-perl`）。安装后，在主配置上下文中从模块目录加载 `ngx_http_perl_module.so`；RHEL 系列的模块目录为 `/usr/lib64/tengine/modules`。容器的 `-perl` 变体默认加载该模块，基础镜像不包含它。调试符号单独打包为 `-debuginfo` / `-debugsource`、`-dbgsym` 或 `-dbg`。

镜像**已正式发布**，仓库为 `ghcr.io/alibaba/tengine`，下表每个标签均面向 amd64 和 arm64。

```sh
docker pull ghcr.io/alibaba/tengine:3.2.0
docker pull ghcr.io/alibaba/tengine:3.2.0-alpine
```

| 基础系统 | 默认标签 | Perl 标签 |
| :--- | :--- | :--- |
| Debian 13 | `3.2.0`、`3.2.0-trixie` | `3.2.0-perl`、`3.2.0-trixie-perl` |
| Alpine 3.24 | `3.2.0-alpine`、`3.2.0-alpine3.24` | `3.2.0-alpine-perl`、`3.2.0-alpine3.24-perl` |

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
   pkg=tengine-3.2.0-20261204172214.el9.x86_64.rpm
   awk -v f="$pkg" '$2 == f' SHA256SUMS | sha256sum -c -
   ```

3. 对于 RPM，使用 `rpm --import tengine-packaging-key.asc` 导入已核实的公钥，再运行 `rpm --checksig "$pkg"`。对于 APK，先核实独立的 RSA 公钥 `tengine-packaging.rsa.pub`，再将其放入 `/etc/apk/keys/`；不要跳过 `apk` 的签名检查。DEB/`.ddeb` 不含包内发布签名，请使用已验签的校验清单验证文件。

**EL7 兼容性说明：** EL7 软件包由该发行版较老的 rpmbuild 构建。很新的 RPM 验证器（如 RPM 6.x）对两个 EL7 服务端主包执行 `rpm --checksig` 会返回非零：其期望的现代头部与载荷摘要缺失，但 RSA/SHA512 签名本身校验通过，整文件 SHA-256 也与已签名清单一致。请在 EL7 原生 RPM 环境验签，或改用已签名的 `SHA256SUMS` 清单校验；不要跳过校验。

## 完整变更与致谢

[3.1.0 至 3.2.0 的完整比较](https://github.com/alibaba/tengine/compare/3.1.0...3.2.0)包含 402 个提交。[英文变更日志](https://github.com/alibaba/tengine/blob/3.2.0/CHANGES.te)与[中文变更日志](https://github.com/alibaba/tengine/blob/3.2.0/CHANGES.cn)各有 126 个分组条目：36 项安全、35 项功能、33 项修复和 22 项行为或构建变更。这是条目数，不是独立漏洞数。[RC6 至正式标签的比较](https://github.com/alibaba/tengine/compare/3.2.0-rc6...3.2.0)仅覆盖最后阶段的增量。

感谢 lianglli、drawing、mrpre、jizhuozhi、lurker-Chen、orbisai0security、YeLi、lhanjian、Yanmei-Liu、weizhixiong、pashunchik、zhsnew 和 dajiaohuang。各项贡献的署名见标签内变更日志，另见 [AUTHORS.te](https://github.com/alibaba/tengine/blob/3.2.0/AUTHORS.te) 和 [THANKS.te](https://github.com/alibaba/tengine/blob/3.2.0/THANKS.te)。