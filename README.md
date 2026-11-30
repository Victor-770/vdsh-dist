# dsh-purge（私有构建 · 中文安装手册）

> 本仓库是 **私有构建**。源码放在私有仓库，这里只提供**打包好的 tgz**，让别人**一行命令就能装**，不需要注册表账号、不需要令牌、不需要 gh 登录。

如果你只想赶快装上，跳到 **[一、一行命令安装](#一一一行命令安装最常用)**。

---

## 一、一行命令安装（最常用）

复制下面这一整行，粘贴到 **PowerShell**，回车：

```powershell
dsh plugin --profile desktop add https://github.com/Victor-770/vdsh-dist/releases/latest/download/victor-770-dsh-purge-1.1.96.tgz
```

装完关掉 DSH 桌面端再重新打开，设置里就会出现破甲面板。

### 这段命令在做什么

| 片段 | 含义 |
| --- | --- |
| `dsh plugin` | DSH 自带的插件管理命令，本质是**在 profile 目录里跑 pnpm** |
| `--profile desktop` | 装到桌面端用的 `desktop` profile。**必填**，不填会报错 |
| `add <url>` | 让 pnpm 装这个 tarball 地址 |
| `releases/latest/download/...` | GitHub Release 的**公开直链**，任何人都能下，无需认证 |

### 为什么这样装不需要配置

pnpm 从 **tarball URL** 安装时，根本不需要访问 npm 注册表，所以：

- 不需要 `.npmrc`
- 不需要 `@scope:registry` 路由
- 不需要 `GITHUB_TOKEN`
- 不需要 `gh auth login`

**包是私有的，但下载地址是公开的。** 源码不会因为这个直链泄露。

---

## 二、安装前必须满足的两个条件

这两条不满足，命令会直接报错。**先花一分钟确认。**

### 条件 1：DSH 已经能跑

```powershell
dsh --version
```

有版本号输出就行。没装 DSH 的话先去装。

### 条件 2：desktop profile 已经初始化过

**先打开一次 DSH 桌面端，然后彻底退出**（不是最小化到托盘，要退出进程）。

没初始化的话会报：

```
Open DeepSeek Harness Desktop once to initialize its profile, then fully quit it before running dsh plugin --profile desktop.
```

看到这句就说明你只是没先开过一次桌面端，开一次再退就行。

---

## 三、装到别的 profile

DSH 有 4 个 profile，`--profile` 后面换成你要装的：

```powershell
# 桌面端（默认，最常用）
dsh plugin --profile desktop add https://github.com/Victor-770/vdsh-dist/releases/latest/download/victor-770-dsh-purge-1.1.96.tgz

# Web 端
dsh plugin --profile web add https://github.com/Victor-770/vdsh-dist/releases/latest/download/victor-770-dsh-purge-1.1.96.tgz

# 无头模式
dsh plugin --profile headless add https://github.com/Victor-770/vdsh-dist/releases/latest/download/victor-770-dsh-purge-1.1.96.tgz
```

> `ds-bot` 是 bot 专用 profile，一般不用管。

---

## 四、验证装好了没

### 4.1 看依赖清单

```powershell
Select-String "$env:USERPROFILE\.dsh\profiles\desktop\package.json" -Pattern "dsh-purge"
```

应该看到：

```json
"@victor-770/dsh-purge": "https://github.com/Victor-770/vdsh-dist/releases/..."
```

### 4.2 看 bundle 列表

```powershell
Select-String "$env:USERPROFILE\.dsh\profiles\desktop\cordis.patch.yml" -Pattern "dsh-purge"
```

应该看到 `id: dsh-purge-bundle` 和 `name: '@victor-770/dsh-purge'`。

### 4.3 看文件真的在

```powershell
Test-Path "$env:USERPROFILE\.dsh\profiles\desktop\node_modules\@victor-770\dsh-purge\package.json"
```

返回 `True` 就是装上了。

### 4.4 最终确认

**重启 DSH 桌面端**，在设置里找破甲面板。有面板就成功了。

---

## 五、升级到新版本

新版本发布后，把 URL 里的版本号换掉，先删后装：

```powershell
# 1. 卸载旧的
dsh plugin --profile desktop remove @victor-770/dsh-purge

# 2. 装新的（版本号按实际改）
dsh plugin --profile desktop add https://github.com/Victor-770/vdsh-dist/releases/latest/download/victor-770-dsh-purge-1.1.97.tgz
```

> 为什么不直接 `add` 覆盖？DSH 的插件管理器对**已装同版本**会拒绝并返回 `already-installed`，所以必须先 `remove`。
>
> 想偷懒的话，`releases/latest/download/<固定文件名>` 里的文件名带版本号，版本变了文件名也会变，所以替换版本号这一步省不掉。

---

## 六、卸载

```powershell
dsh plugin --profile desktop remove @victor-770/dsh-purge
```

如果装的时候用的是老版本裸名 `dsh-purge`，就用：

```powershell
dsh plugin --profile desktop remove dsh-purge
```

卸载后重启桌面端，面板消失即成功。

---

## 七、常见问题

### ❌ `ERR_PNPM_FETCH_404` / `404 Not Found`

**原因**：URL 里的版本号写错了，或者那个 Release 还没发。

**排查**：浏览器打开这个地址，能下载就没问题：

```
https://github.com/Victor-770/vdsh-dist/releases
```

看看最新版本号是多少，把命令里的 `1.1.96` 换成实际的。

### ❌ `Open DeepSeek Harness Desktop once to initialize its profile`

**原因**：desktop profile 没初始化。

**解决**：打开一次桌面端 → 彻底退出 → 再跑命令。

### ❌ `Ignored build scripts: @victor-770/dsh-purge`

**这不是错误，是 pnpm 11 的安全策略**，可以忽略。

为什么可以忽略：本构建已经把本体配置写进了 bundle 层的 `cordis.patch.yml`（`id: dsh-purge-bundle`），**不依赖 postinstall 也能正常自举**。

如果你强迫症发作想让脚本也跑，装完之后补一条：

```powershell
cd "$env:USERPROFILE\.dsh\profiles\desktop"
pnpm rebuild @victor-770/dsh-purge
```

### ❌ `already-installed`

**原因**：这个版本已经装过了。

**解决**：先 `remove` 再 `add`，见 [五、升级到新版本](#五升级到新版本)。

### ❌ 装了但面板没出现

按顺序试：

```powershell
# 1. 确认依赖在
Select-String "$env:USERPROFILE\.dsh\profiles\desktop\package.json" -Pattern "dsh-purge"

# 2. 确认 bundle 在
Select-String "$env:USERPROFILE\.dsh\profiles\desktop\cordis.patch.yml" -Pattern "dsh-purge"

# 3. 确认文件在
Test-Path "$env:USERPROFILE\.dsh\profiles\desktop\node_modules\@victor-770\dsh-purge"
```

三处都有还不出面板，**彻底退出桌面端**（任务管理器里确认 `DeepSeek Harness` 进程没了）再开。

### ❌ `dsh: command not found` / `dsh 不是内部或外部命令`

**原因**：DSH 没装，或者它的 bin 目录不在 PATH。

**解决**：用完整路径：

```powershell
& "D:\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd" plugin --profile desktop add <url>
```

（路径按你自己的安装位置改）

---

## 八、校验文件完整性（可选，但推荐）

担心下载的文件被人动过手脚，可以核对 SHA256：

```powershell
# 1. 先手动下载 tgz 到 D:\share
# 2. 算哈希
(Get-FileHash "D:\share\victor-770-dsh-purge-1.1.96.tgz" -Algorithm SHA256).Hash.ToLower()
```

对比 Release 页面里写的哈希值。一致就是原包。

```
1.1.96  SHA256: e1e7e76d4bdbbf4d9ec5893694a51372a993bac0915ca85767c1f8a997a2f5be
```

---

## 九、给维护者：发新版本

### 9.1 改代码后发布到 GitHub Packages（可选，团队内部用）

```powershell
cd $env:USERPROFILE\.dsh\dsh-purge-src
$env:GH_TOKEN = "ghp_带 write:packages 的令牌"
node scripts/publish-ghpkg.mjs patch --tag
```

> 发布到 `@victor-770/dsh-purge`（GitHub Packages），只有持 `read:packages` 令牌的人能装。**普通用户不用这条**，用上面的 tgz 直链。

### 9.2 打包并传到本仓库（给所有人用的一行命令）

```powershell
# 1. 打包
cd $env:USERPROFILE\.dsh\dsh-purge-src
npm pack --pack-destination D:\share

# 2. 算哈希
(Get-FileHash "D:\share\victor-770-dsh-purge-<版本>.tgz" -Algorithm SHA256).Hash.ToLower()

# 3. 建 Release 并上传
gh release create v<版本> "D:\share\victor-770-dsh-purge-<版本>.tgz" `
  --repo Victor-770/vdsh-dist `
  --title "dsh-purge <版本>" `
  --notes "SHA256: <哈希>"
```

### 9.3 同步更新本 README

把文中的 `1.1.96` 全部替换成新版本号（共 6 处），提交推送：

```powershell
cd $env:USERPROFILE\.dsh\vdsh-dist
git add -A
git commit -m "docs: 1.1.97"
git push
```

---

## 十、方案对比（为什么选 tgz 直链）

| 方式 | 对方配置量 | 源码私密性 | 自动更新 | 适合谁 |
| --- | --- | --- | --- | --- |
| **本仓库 Release 直链** | **零** | 源码不外传，包公开 | 手动换版本号 | **发给任何人** |
| GitHub Packages | `.npmrc` + 令牌 | 最高 | 可列版本 | 团队内部 |
| 直接发 tgz 文件 | 零 | 最高 | 无 | 1-2 个人 |
| 公共 npm | 零 | **全泄露** | 自动 | 千万别 |

核心结论：**分发是靠「能不能下载」，不是靠「是不是私有包」。** 把打好的 tgz 放公开 Release，源码留在私有仓库，两头都满足。

---

## 十一、安全提示

- 这个包带 `postinstall` 脚本，会改写目标 profile 的 `package.json` 和 `cordis.patch.yml`。装之前建议备份这两个文件。
- 本构建已做 **bundle 层自举**，即使脚本被 pnpm 拦掉，插件也能正常加载。
- 只从本文档给出的地址下载。任何第三方转发的 tgz，请先核对 [八](#八校验文件完整性可选但推荐) 的哈希。
- 装完不需要重启系统，但**必须重启 DSH 桌面端**。

---

## 许可

上游 `dsh-purge` 为 Apache-2.0。本仓库仅是私有构建的**分发点**，不含源码，署名与来源见私有仓库内的 `LICENSE` / `NOTICE`。
