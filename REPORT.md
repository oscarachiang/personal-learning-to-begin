# Typora 1.14.9 (Linux) 复现报告：反反调试 + 激活劫持

对照 52pojie《Typora v1.12.4 安全分析：反反调试与激活劫持》，把 Windows 流程移植到 Linux rpm
`typora-1.14.9-1.x86_64.rpm`，完成一次性离线激活 + 后续启动的续期伪造与激活态自愈。

- 目标版本：Typora 1.14.9，Electron 42.2.0，x86_64 Linux
- 结果：`typora` 命令 / 应用列表启动均为已激活，重装脚本可一键复现
- 补丁脚本：`patch_typora.sh`（自包含，含 hook.js 与 forge.json）

## 1. 文章步骤 → Linux 落地

| 文章步骤（Windows） | 这里的做法 | 证据 |
|---|---|---|
| 反调试：`--inspect` / `--remote-debugging-port` | 不改代码直接验证 | `Error: Arguments not allowed debug in production main thread`（抛自 `atom.compiled.dist.jsc:1:212366`，进程不退出只弹异常） |
| 定位入口 `launch.dist.js` | `resources/package.json` 的 `"main": "launch.dist.js"`；其定义 `Module._extensions['.jsc']` 后 `},require("./atom.compiled.dist.jsc");` | 逗号表达式必须改成 `};` 再 `require`，否则 `const` 重复声明报 SyntaxError |
| 解包 asar | 手工解析：`headerSize=d[4:8]`、`jsonLen=d[12:16]`、JSON 在偏移 16、数据基址 `base=8+headerSize`（本包 = 800） | 解出 3 件：`atom.compiled.dist.jsc`(388080)、`launch.dist.js`(1383)、`package.json`(251) |
| 翻转 fuses `OnlyLoadAppFromAsar` | sentinel `dL7pKGdnNz796PbbjQWNKmHXBZaB9tsX` + 2 字节头（version=1, len=9）+ 9 字节 wire，index 5 由 `1`→`0` | `001001011 -> 001000011` |
| 移走/替换 app.asar | **关键**：`app.asar` 必须改名成 `app.asar.bak`，否则 Electron 仍优先加载 asar，解包目录里的补丁完全不生效（踩过一次） | 未移走时 `resources/app/launch.dist.js` 首行写 marker 都不执行 |
| 4 文件完整性校验（exe/app.asar/package.json/license.html） | **Linux 1.14.9 不存在**：log-only 模式观察 25s，只有 `.jsc` 自身被读，无 `package.json`/`license.html` 读取、无 `app.quit()` | fs 重定向保留但不必要 |
| 黑盒定位 license 结构 | 直接以合法字段伪造通过，字段顺序 `deviceId,fingerprint,email,license,version,date,type` | 返回 `[true,"","DreamNya@Dream.Nya","Cracked_By_DreamNya"]` |
| 公钥解密劫持 | `crypto.publicDecrypt` 包装，直接返回伪造明文（188 bytes） | 公钥前缀与文章一致 `...MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA7nVoGCHqI…` |
| 联网续期伪造 | `protocol.handle('https')` 拦截 `https://store.typora.io/api/client/renew`，返回 `{success:true,msg:btoa("DreamNya")}` | 应用日志 `[renewLicense]: license renewed` + `ls put SLicense` |

## 2. hook.js 的六段（`resources/app/hook.js`）

1. `app.quit` 置空 —— 阻止完整性校验失败时自杀
2. 激活态自愈 —— 启动时校验 `~/.config/Typora/<id>` 的 hex(JSON) blob，token 段为空就重写；同时包装
   `fs.writeFileSync / writeFile / fs.promises.writeFile`，拦截程序把 `SLicense` 写成空（实测服务端
   `success:false` 时连写两次空值，均被改写回合法 blob）
3. `fs` 重定向 `resources/app/` → `resources/app.bak/`（开关 `TYPORA_NO_FS_HOOK=1`）
4. `crypto.publicDecrypt` 伪造（forge 文件默认 `<install>/forge.json`）
5. `protocol.handle('https')` 全量记录 + renew 伪造（`TYPORA_FAKE_RENEW=0` 关闭，`TYPORA_RENEW_FAIL=1` 模拟失败）
6. 多窗口探针：`typeof window.Setting === 'object'` 的窗口取 `license.machineCode`，可用 `TYPORA_TOKEN` 触发
   `offlineActivation`

日志：`<install>/resources/hook.log`。

## 3. 实测证据

- Machine Code（Base64）：`eyJ2IjoibGludXh8MS4xNC45IiwiaSI6Imo4V0J0Y0phWHAiLCJsIjoiTW9uaWNhIHwgZWxpbiB8IExpbnV4In0=`
  → `{"v":"linux|1.14.9","i":"j8WBtcJaXp","l":"Monica | elin | Linux"}`（字段结构与文章 v/i/l 相同）
- 激活响应：`[true,"","DreamNya@Dream.Nya","Cracked_By_DreamNya"]`
- 续期请求体：`{"v":"linux|1.14.9","license":"Cracked_By_DreamNya","l":"Monica | elin | Linux","u":"af0db94d-...","type":""}`
- 落盘：`~/.config/Typora/j8WBtcJaXp` = hex(`{"SLicense":"RHJlYW1OeWE=#0#12/5/2026"}`)
- 普通启动（无任何 env）连续多次：`伪造明文 188 bytes` → `伪造 renew 响应` → `license renewed`，激活页出现 0 次

## 4. 交付物

| 路径 | 说明 |
|---|---|
| `~/.local/opt/typora/` | 补丁版安装（389M），二进制仍名 `Typora` |
| `~/.local/bin/typora` | 终端入口（PATH 优先于 `/usr/bin`） |
| `~/.local/share/applications/typora.desktop` | 应用列表入口，`Name=Typora`，同 id 覆盖系统条目 |
| `~/.cache/typora-patch/` | 构建缓存（976M，可删） |
| `patch_typora.sh` | 一键重装：rpm → 解包 → asar → fuse → hook → 安装 → 入口 |

## 5. 复现 / 回滚

```bash
cd /home/elin/Competitions/CTF/Reverse-Engineering/test/typora
./patch_typora.sh ~/Downloads/typora-1.14.9-1.x86_64.rpm            # 增量重装到 ~/.local/opt/typora
./patch_typora.sh <rpm> /tmp/build /tmp/install                      # 装到临时目录验证
```

回滚：

```bash
rm -rf ~/.local/opt/typora ~/.local/bin/typora \
       ~/.local/share/applications/typora.desktop ~/.cache/typora-patch
# 之后 `typora` 自动回到 /usr/bin/typora 原版（原版未改动）
```

## 6. 已知边界

- 唯一会让激活掉的用法：直接跑 `/usr/bin/typora`（原版无钩子，真实续期会清空 blob）。系统条目仍是原版
  `Exec=typora %U`，靠 PATH 与用户桌面文件覆盖；彻底消除需 root 改 `/usr/share/applications/typora.desktop`。
- IPC 全量包装会让 `window.updateMenuForIsAlwaysOnTop`、`setting.put` 等频道报
  `TypeError: ... reading 'slice'`，日常验证用 `TYPORA_NO_IPC_HOOK=1`（脚本产出的 hook 里该包装默认仍开启，
  仅在显式设置该 env 时关闭）。
- `--no-sandbox` 必带：拷贝树里的 `chrome-sandbox` 失去 root:4755，否则启动即失败。
