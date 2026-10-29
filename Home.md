# ✏️贡献 

**每个人都可以更新页面，`chsrc` 将根据 `Wiki` 的最新状态信息来实现**。

<br>

# 🪴说明

有关**镜像站**和**源**等术语，请参考 [doc/Write-A-Recipe-Even-If-You-Dont-Know-C.md](https://github.com/RubyMetric/chsrc/blob/main/doc/Write-A-Recipe-Even-If-You-Dont-Know-C.md#%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5)

<br>

**本页列出 `chsrc` 支持的通用镜像站与专用镜像站，与代码双向同步（`@sync`）**：

- 通用镜像站统一定义在 [src/framework/mirror.c](https://github.com/RubyMetric/chsrc/blob/main/src/framework/mirror.c)，并在 [src/recipe/menu.c](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/menu.c) 的 `chsrc_init_menu ()` 中 `add()` 注册，注册顺序即下方表格顺序；
- 专用镜像站分散在各 recipe 中，形如 `static MirrorSite_t Xxx = { IS_DedicatedMirrorSite, ... }`，本页**专用镜像站**一节已汇总全部此类定义；
- `chsrc set <dish> <code>` 中的 `<code>` 即镜像站代码；`chsrc ls mirrors` 打印的就是 `menu.c` 中注册的全部镜像站。

<br>

**注意**：镜像站注册在总表中，并不代表每个 `dish` 都能使用它。若某个 `dish` 的 `def_sources_begin()` 中没有列出该镜像站，`chsrc set` 会提示「镜像站存在，但未提供该软件源」（见 [src/framework/dish.c](https://github.com/RubyMetric/chsrc/blob/main/src/framework/dish.c)）。因此下方备注中标出了**暂无 recipe 引用**的镜像站。

<br>

# 📖教育网镜像站

更新时间：`2026-10-29`（对应 `v0.2.7.3`）

**以下排序方式基于各教育网镜像站的权威性、参考价值、服务质量、镜像站速度等多方面综合考量，是一种主观性较强的排序方式。`chsrc` 将会以此排序作为参考（并非作为标准），适当调整推荐给用户使用的源的顺序。**

<br>

| 镜像站名称 | 镜像站URL | chsrc 支持 | 备注 |
|---|---|:-:|---|
| 校园网联合镜像站(MirrorZ)         | https://mirrors.cernet.edu.cn/ | 已启用 :white_check_mark: | 重点关注|
| 清华大学开源软件镜像站 Tuna       | https://mirrors.tuna.tsinghua.edu.cn/ | 已启用 :white_check_mark: | 重点关注|
| 上海交通大学**致远**镜像站 SJTUG  | https://mirrors.sjtug.sjtu.edu.cn/ | 已启用 :white_check_mark: | 重点关注 |
| 上海交通大学**思源**镜像站 SJTUG  | https://mirror.sjtu.edu.cn         | 已启用 :white_check_mark: | 重点关注；部分 dish（如 flathub）思源站兼容性不佳，代码建议两台服务器分别测速 |
| 北京外国语大学开源软件镜像站 BFSU | https://mirrors.bfsu.edu.cn/     | 已启用 :white_check_mark: | 重点关注|
| 中国科学技术大学开源软件镜像 USTC | https://mirrors.ustc.edu.cn/     | 已启用 :white_check_mark: | 重点关注|
| 浙江大学开源软件镜像站      ZJU   | https://mirrors.zju.edu.cn/     | 已启用 :white_check_mark: | |
| 吉林大学开源镜像站          JLU   | https://mirrors.jlu.edu.cn/     | 已启用 :white_check_mark: | |
| 兰州大学开源社区镜像站      LZUOSS | https://mirror.lzu.edu.cn/      | 已启用 :white_check_mark: | Perl 的 CPAN 源使用其备用域名 `mirrors.lzu.edu.cn` |
| 北京大学开源镜像站         PKU    | https://mirrors.pku.edu.cn/     | 已启用 :white_check_mark: | |
| 北京交通大学自由与开源软件镜像站   | https://mirror.bjtu.edu.cn/     | 已启用 :white_check_mark: | |
| 南方科技大学开源软件镜像站 SUSTech | https://mirrors.sustech.edu.cn/ | 已启用 :white_check_mark: | |
| 南京大学开源镜像站          NJU  |  https://mirrors.nju.edu.cn/    | 已启用 :white_check_mark: | |
| 西安交通大学软件镜像站     XJTU  | https://mirrors.xjtu.edu.cn/    | 已启用 :white_check_mark: | 自 `v0.2.2-alpha1`，暂无速度报告 |
| 华中科技大学开源镜像站 HUST      | https://mirrors.hust.edu.cn/         | 已启用 :white_check_mark:  | 速度目前测试较慢，暂时少用其源 |
| 中科院软件所智能软件研究中心开源镜像站 | https://mirror.iscas.ac.cn/ | 已启用 :white_check_mark: | 自 `v0.1.9-beta3`，暂无速度报告 |
| 哈尔滨工业大学开源软件镜像站 HIT | https://mirrors.hit.edu.cn/           | 已启用 :white_check_mark: | 自 `v0.2.2-alpha1`，暂无速度报告；**暂无 recipe 引用** |
| 华南农业大学开源软件镜像站 SCAU   | https://mirrors.scau.edu.cn/    | 已启用 :white_check_mark: | 自 `v0.1.9-beta3`，暂无速度报告 |
| 南京工业大学开源软件镜像站 NJTech | https://mirrors.njtech.edu.cn/  | 已启用 :white_check_mark: | 自 `v0.1.9.6`，暂无速度报告 |
| 南阳理工学院开源软件镜像站 NYIST  | https://mirror.nyist.edu.cn/          | 已启用 :white_check_mark: | 自 `v0.1.9.8`，暂无速度报告 |
| 山东大学镜像站            SDU    | https://mirrors.sdu.edu.cn/           | 已启用 :white_check_mark: | 自 `v0.1.9.8`，暂无速度报告 |
| 齐鲁工业大学开源镜像站    QLU    | https://mirrors.qlu.edu.cn/           | 已启用 :white_check_mark: | 自 `v0.2.2-alpha1`，暂无速度报告；**暂无 recipe 引用** |
| 重庆邮电大学开源镜像站    CQUPT   | https://mirrors.cqupt.edu.cn/         | 已启用 :white_check_mark: | 自 `v0.1.9.8`，暂无速度报告 |
| 河南省教育科研网镜像站 HERNET     | https://mirrors.ha.edu.cn/      | 已启用 :white_check_mark: | 自 `v0.2.7.2`，暂无速度报告 |
| 大连东软信息学院开源镜像站 Neosoft | https://mirrors.neusoft.edu.cn/       | 已启用 :white_check_mark: | 自 `v0.2.2-alpha1`，暂无速度报告；源已改为 `https`；**暂无 recipe 引用** |

<br>

以下教育网镜像站已在代码中注释，`chsrc` 不再启用：

| 镜像站名称 | 镜像站URL | chsrc 支持 | 备注 |
|---|---|:-:|---|
| 重庆大学开源软件镜像站 CQU | https://mirrors.cqu.edu.cn/ | 已弃用 :x: | 自 `v0.2.1.3` 启用；因全面封杀校外 IP，自 `v0.2.7.2` 起弃用 |

<br>

以下镜像站仅供校园内使用或对校外访问有较大限制，`chsrc` 不收录

1. 电子科技大学镜像站 http://mirrors.uestc.cn/
2. 西北农林科技大学镜像站 https://mirrors.nwafu.edu.cn/

<br>

# ⚖️商业公司镜像站

更新时间：`2026-10-29`（对应 `v0.2.7.3`）

| 镜像站名称 | 镜像站URL | chsrc 支持 | 备注 |
|---|---|:-:|---|
| 阿里巴巴开源镜像站(公网) | https://developer.aliyun.com/mirror/ | 已启用 :white_check_mark: | 自 `v0.0.1`；实际源域名为 `mirrors.aliyun.com`，Java 使用 `maven.aliyun.com` |
| 腾讯软件源(公网) | https://mirrors.tencent.com/ | 已启用 :white_check_mark: | 自 `v0.0.1`；相当一部分 recipe 的实际源域名为 `mirrors.cloud.tencent.com`，测速亦然 |
| 华为开源镜像站   | https://mirrors.huaweicloud.com/ | 已启用 :white_check_mark: | 自 `v0.1.3`，速度较快 |
| 华为开源镜像站(CDN) | https://repo.huaweicloud.com/  | 已启用 :white_check_mark: | 自 `v0.2.3`，代码 `huawei-cdn` |
| 火山引擎开源软件镜像站(公网) | https://developer.volcengine.com/mirror/ | 已启用 :white_check_mark: | 自 `v0.1.7`；测速使用 `mirrors.volces.com` |
| 网易开源镜像站 | https://mirrors.163.com/ | 已启用 :warning: | 自 `v0.0.1`；`2025-06-20` 代码批注：速度始终过低，不建议再使用，目前仍保留启用状态 |
| 搜狐开源镜像站 | https://mirrors.sohu.com/ | 已启用 :warning: | 自 `v0.0.1`；`2025-06-20` 代码批注：速度始终过低，不建议再使用，目前仍保留启用状态 |

<br>

以下商业公司镜像站在代码中已定义但被注释（需要相应网络环境才能访问，故不启用）：

| 镜像站名称 | 镜像站URL | chsrc 支持 | 备注 |
|---|---|:-:|---|
| 阿里巴巴开源镜像站(ECS VPC网络) | https://mirrors.cloud.aliyuncs.com/ | 未启用 :no_entry_sign: | 需阿里云 ECS VPC 网络 |
| 阿里巴巴开源镜像站(ECS 经典网络) | https://mirrors.aliyuncs.com/ | 未启用 :no_entry_sign: | 需阿里云 ECS 经典网络 |
| 腾讯软件源(内网) | https://mirrors.cloud.tencentyun.com/ | 未启用 :no_entry_sign: | 需腾讯云内网；多个 recipe 中保留了注释掉的源行 |
| 火山引擎开源软件镜像站(内网) | https://mirrors.ivolces.com/ | 未启用 :no_entry_sign: | 需火山引擎内网 |

<br>

# 🎯专用镜像站

这些镜像站只服务某一类软件生态，定义在各 recipe 文件中，同样在 `src/recipe/menu.c` 中注册，可用 `chsrc set <dish> <code>` 指定。

更新时间：`2026-10-29`（对应 `v0.2.7.3`）

| 镜像站名称 | code | 源URL | 适用 dish | 定义位置 | 备注 |
|---|---|---|---|---|---|
| Ruby China 社区 | `rubychina` | https://gems.ruby-china.com/ | `ruby` (gem/bundler) | [src/recipe/lang/Ruby/Ruby.c#L5](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Ruby/Ruby.c#L5) | 自 `v0.1.8`；该站实际已于 `2026-07-21` 停用（见 [ruby-china.org/topics/44619](https://ruby-china.org/topics/44619)），`Ruby.c` 中的源行已注释，其 dish 现改用 USTC；总表保留以致敬 |
| Emacs China 社区 | `emacschina` | https://elpamirror.emacs-china.org/ | `emacs` (elpa) | [src/recipe/ware/Emacs.c#L5](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/ware/Emacs.c#L5) | 自 `v0.1.8`；暂无测速链接 |
| npmmirror（阿里云赞助） | `npmmirror` | https://registry.npmmirror.com | `npm`、`nodejs-binary` | [src/recipe/lang/JavaScript/Node.js-binary.c#L5](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/JavaScript/Node.js-binary.c#L5) | 自 `v0.1.8`；`nodejs-binary` 使用其二进制目录 https://npmmirror.com/mirrors；暂无测速链接 |
| Goproxy.cn（七牛云） | `goproxy.cn` | https://goproxy.cn | `go` | [src/recipe/lang/Go.c#L5](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Go.c#L5) | 自 `v0.1.8`；华为 `goproxy` 源因 [GitHub #227](https://github.com/RubyMetric/chsrc/issues/227) 暂时停用 |
| GOPROXY.IO | `goproxy.io` | https://goproxy.io | `go` | [src/recipe/lang/Go.c#L12](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Go.c#L12) | 自 `v0.1.8` |
| RsProxy.cn（字节跳动基础架构 Dev Infra） | `rsproxycn` | https://rsproxy.cn | `rust` (cargo)、`rustup` | [src/recipe/lang/Rust/common.h#L10](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Rust/common.h#L10) | 自 `v0.2.0`；cargo 使用 https://rsproxy.cn/index/ |
| Flutter 社区 CFUG | `cfug` | https://flutter.cn | `dart` (pub)、`flutter` | [src/recipe/lang/Dart/common.h#L12](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Dart/common.h#L12) | 自 `v0.2.2`；实际源为 https://pub.flutter-io.cn 与 https://storage.flutter-io.cn |
| 深圳支流科技 api7.ai | `api7` | https://www.apiseven.com | `lua` (luarocks) | [src/recipe/lang/Lua.c#L5](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Lua.c#L5) | 自 `v0.1.8`；源为 https://luarocks.cn；暂无测速链接 |
| 上海道客网络科技 DaoCloud | `daocloud` | https://docker.m.daocloud.io | `docker` (dockerhub) | [src/recipe/ware/Docker/Docker.c#L7](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/ware/Docker/Docker.c#L7) | 自 `v0.2.0`；测速链接为临时占位，因为 Docker Hub 镜像站普遍缺少可测速的大文件 |
| 杭州飞致云 FIT2CLOUD | `fit2cloud` | https://docker.1panel.live | `docker` (dockerhub) | [src/recipe/ware/Docker/Docker.c#L15](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/ware/Docker/Docker.c#L15) | 自 `v0.1.8`；暂无测速链接 |
| Cloud Native Build（CNB，腾讯） | `cnb` | https://cnb.cool/astral-sh/python-build-standalone | `uv-python-build` | [src/recipe/lang/Python/uv/uv-python-build.c#L16](https://github.com/RubyMetric/chsrc/blob/main/src/recipe/lang/Python/uv/uv-python-build.c#L16) | 自 `v0.2.7.1`；**尚未在 `menu.c` 的镜像站总表中 `add()`**，故 `chsrc ls mirrors` 不显示它 |

<br>

`src/recipe/recipe-template.c` 中的 `RubyInstaller`、`Gitee` 等条目只是编写 recipe 时的示例模板，并非真实收录的镜像站。

<br>

# 🔗同一镜像站在 recipe 中使用的其他域名

部分通用镜像站对不同类型的内容使用了不同域名，登记于此以便核对：

| 镜像站 | 主页域名 | recipe 中出现的其他域名 | 使用处 |
|---|---|---|---|
| Tuna | mirrors.tuna.tsinghua.edu.cn | mirror.tuna.tsinghua.edu.cn | OpenWrt |
| USTC | mirrors.ustc.edu.cn | crates-io.proxy.ustclug.org | Rust Cargo（crates.io 索引代理） |
| LZUOSS | mirror.lzu.edu.cn | mirrors.lzu.edu.cn | Perl CPAN |
| Ali | mirrors.aliyun.com | maven.aliyun.com | Java |
| Tencent | mirrors.tencent.com | mirrors.cloud.tencent.com | Java、npm、PyPI、nodejs-binary、Alpine、OpenWrt、archlinuxcn |
| Huawei | mirrors.huaweicloud.com | repo.huaweicloud.com | 已作为独立镜像站 `huawei-cdn` 收录 |
| Volcengine | developer.volcengine.com/mirror | mirrors.volces.com | 测速与源地址 |
