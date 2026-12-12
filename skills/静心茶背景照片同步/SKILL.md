---
name: 静心茶背景照片同步
description: 把 macOS「照片」App 的 iCloud 相簿「静心茶海报背景」里的照片导出到静心茶海报素材收件箱，再按内容哈希/指纹自动归类到未用/已用/退役/重复/低清。也回答「哪些背景照片没用过」「相簿怎么导出」「照片 App 授权怎么弄」。触发词：同步背景照片、iCloud 相簿同步、相簿导出、读取相簿新增照片、照片授权、更新海报背景库、哪些背景照片没用过、背景照片一览。
agent_created: true
---

# 静心茶背景照片同步

> **唯一权威**：`~/企业云同步盘/海报制作素材/00-资产约定.md`
> **相簿通道专文**：`00-iCloud相簿同步-授权与定时.md`（**第 00 节 = 现行操作**）
> **给其他 AI 窗口的交接版**：`00-交接指引-给其他窗口.md`
> 本技能只管「新照片怎么进来」；选图来源与用完处置见交接指引。路径一律相对锚点，**不写 `/Users/<用户名>`**。

---

## 一、现行链路（2026-12-12 跑通）

```
Lee 看到照片 → 存进 iCloud 相簿「静心茶海报背景」
  → ~/Applications/JXTeaAlbumExportV2.app（PhotoKit，已获 Photos readWrite）
      mode=thumbs 导出相簿全部为 2400px 最长边 JPEG
  → ~/Library/Application Support/JXTeaAlbumExport/export/aNNNN.jpg + meta.json（含 asset id）
  → scripts/ingest_inbox.py --from-dir <export/>   只读预判：全新/低清/已用/重复/退役
  → 只把「全新 / 低清」拷进 收件箱/（已纳入的不拷，避免多余副本）
  → scripts/ingest_inbox.py --apply                自动分流 + 刷新场次表
  → scripts/fix_paths.py --apply --index           重建索引
  → scripts/build_photo_index_html.py              重建一览页
```

分流落点：`photos/`（全新，长边 ≥2250px）｜`photos/已用/`｜`photos/已用/退役/`｜`photos/已用/重复副本/`｜`低清归档/`。

**为什么不用 AppleScript**：`scripts/sync_album_to_inbox.py`（按 Photos media item id 增量、`export using originals`）至今
仍 `-10004`——TCC 分层授权只通了「自动化」层（`get version`=12.0），读图库内容被拒；非沙箱同样失败，
`tccutil` / TCC.db 也不可读，需完全磁盘访问。**该脚本保留但暂不作为运行入口**，历史排查见专文 2.4 节。

## 二、导出工具（唯一能读相簿的通道）

| 项 | 值 |
|---|---|
| App | `~/Applications/JXTeaAlbumExportV2.app`（bundle `local.jxtea.albumexport.v2`） |
| 配置 | `~/Library/Application Support/JXTeaAlbumExport/mode.txt` = `thumbs` |
| 启动 | `open -n -a ~/Applications/JXTeaAlbumExportV2.app` |
| 结果 | 同目录 `result.txt`：`STATUS_RW=3` / `ALBUM_COUNT=N` / `EXPORT_OK=N/N` |
| 产物 | `export/a0001.jpg…` + `meta.json`（`file` / `id` / `w` / `h` / `date`，按 creationDate 升序命名） |
| 规格 | `PHImageManager` targetSize 2400×2400 aspectFit、q0.92 → 最长边 2400（竖版导出宽 1800/1350） |
| 源码 | `~/Library/Application Support/JXTeaAlbumExport/export.swift` |

⚠️ **授权按 cdhash 判定**：重编译 / 替换二进制 / 注入 dylib 会让授权退回 notDetermined，工具已定版，**不要再改**。
若 `STATUS_RW=0` + `AUTH_CALLBACK=2`（denied）：系统设置 → 隐私与安全性 → 照片 → 打开该 App；用 `open -n -a`
（重签后 `open -a` 偶发 Launch failed 162）。`mode=count` 只数数、`mode=originals` 按 `ids.txt` 选 asset（导出尺寸仍是 2400）。

## 三、增量与「已纳入」怎么判

不按文件名、也不靠 asset id 直接判断，一律走 `ingest_inbox.py` 的判定链：

```
黑名单 → 已用证据 md5 → 文件名台账 → 定稿成品指纹(≥0.90)
      → 池内原图整图指纹(≥0.97) → 池内同内容 md5 → 长边 <2250 归档 → 全新
```

`meta.json` 的 `id` 用于留痕映射（对照 `台账/相簿补图-1116-1122.json`、`台账/相簿入库-1212.json`）。
**12-12 实例**：相簿 89 张 → 全新 67 / 低清 2 / 已用 16 / 重复 4 → 只入 69 张，20 张已纳入的不动。
已用 16 里 5 张是 11-22 补图（md5 完全命中）、11 张是定稿成品指纹 ≥0.90；重复 4 张是池内同画面原图副本。

## 四、命令

```bash
cd ~/企业云同步盘/海报制作素材
PY=~/.workbuddy/binaries/python/envs/default/bin/python
E=~/Library/Application\ Support/JXTeaAlbumExport/export

open -n -a ~/Applications/JXTeaAlbumExportV2.app        # ① 导出相簿
$PY scripts/ingest_inbox.py --from-dir "$E"              # ② 只读预判（看 台账/入库报告.md）
# ③ 按报告只把 全新/低清 拷进 收件箱/，命名建议 1212-album-aNNNN.jpg（纯 ASCII，可追溯）
$PY scripts/ingest_inbox.py --apply                      # ④ 落盘 + 自动刷新场次表
$PY scripts/fix_paths.py --apply --index                 # ⑤ 全库修 HTML src + 重建索引（幂等）
$PY scripts/build_photo_index_html.py                    # ⑥ 重建 背景照片一览.html

$PY scripts/sync_album_to_inbox.py --check               # AppleScript 通道测授权（仍未通，历史用）
```

`ingest_inbox.py` 默认 dry-run，`--apply` 才落盘；`--tidy` 默认关闭。

## 五、高清门槛（12-12 修正：按长边）

`HD_MIN_WIDTH = 2250`，判定用 **`max(width, height)`**，不是宽度。
原因：PhotoKit 导出统一 2400 最长边，竖版原片（原片 3024×4032 / 6048×8064）导出后宽仅 1800/1350，
按宽度会把 36 张高清竖图误归 `低清归档/`；卡片照片区 2250×1280，长边够用即可，且 Lee 11-22 明确
「清晰度先不用管，手机浏览为主」。修正前后同一批判定：全新 31 / 低清 38 → **全新 67 / 低清 2**。
`低清归档/` 里原有的 664–1182px 相册缩略版长边仍 <2250，不受影响。

## 六、定时任务

| 项 | 值 |
|---|---|
| 名称 | 静心茶 · iCloud 相簿背景照片增量同步 |
| ID | `32bafd96-1bbd-43e1-9fd8-352191101299` |
| 频率 | 每天 09:30 |
| 状态 | **PAUSED**；且 prompt 仍指向未通的 AppleScript 脚本，**启用前必须先改成第四节流程** |

WorkBuddy 需在运行、Mac 未休眠。

## 七、核心规则（踩过的坑，勿改）

1. **按 md5 内容哈希 / 指纹判重，绝不按文件名。** 池里 `IMG_7558.jpeg` 等与 iCloud 导出同名文件是不同照片。
2. **HEIC/PNG 转 JPEG**（`sips`），Chrome headless 导出海报不认 HEIC；原始 HEIC 留 `收件箱/已转换/` 备查。
3. **中文 / `·` 文件名 NFC 归一**：APFS 存 NFD，手写字符串比对会静默失配；一律 Python `os.listdir()`，绝不用 shell `grep`/`sed` 匹配中文名。
4. **重名用「空格+序号」**，绝不覆盖。
5. **已用判定三来源并集**：`photos/已用/` 物理目录 + `used-photos.json` 的 `all_used`/`batches` + 黑名单 pattern；黑名单优先级最高（退役）。
6. **新照片一律先过 `收件箱/`**，不直接进 `photos/`；`used-photos.json` 主台账**不写**，每批单独落 `台账/批次-入库-*.json`。
7. **收件箱视频（.mov/.mp4 等）直接删除**（Lee 11-16 定）：不归档、不写台账、不进池，优先移废纸篓以便回退。
8. 批内先查连拍重复（64×64 灰度相关度 ≥0.97）；12-12 相簿 89 张最高 0.9084，无重复。
9. 物理目录是唯一权威，索引只是辅助；移动后必须同步改 HTML `src` 并重建索引。

## 八、⛔ 已废弃

- 本技能目录里的 `scripts/sync_bg_photos.py`：绕过收件箱直写 `photos/` 顶层、默认导出渲染低清 JPG、硬编码绝对路径、重建索引会覆盖 5 分区口径。**禁止运行**。
- `scene_dedup.py build` 扫全库（SKIP_DIRS 未含 低清归档/台账/成品/收件箱）。
- 直读 `~/Pictures/*.photoslibrary` 的 SQLite / `originals`：TCC 拒绝，已验证死路。

## 九、免授权兜底

照片 App 打开相簿 → 全选 → 文件 → 导出 → 导出 N 张照片（格式选**原片**）→ 存到文件夹，然后：

```bash
$PY scripts/ingest_inbox.py --apply --from-dir ~/Downloads/相簿导出
```

Lee 手动把照片拷进 `收件箱/` 也走同一条归类流程。

## 十、输出

- `台账/入库报告.md` / `.json`：每张照片的 `verdict` 与 `reasons`
- `台账/批次-入库-<时间戳>.json`：一批一文件，不写主台账
- `台账/相簿入库-<日期>.json`：asset id ↔ 入池文件名映射、已纳入清单、回退说明
- `photo-index.json`（5 分区）、`台账/场次表.json`、`背景照片一览.html`

## 典型问答

- 「还有哪些没用过」→ `photo-index.json` 里 `zone=unused`，或打开 `背景照片一览.html`
- 「相簿新增照片入库」→ 第四节流程
- 「照片 App 授权怎么弄」→ 专文 2.4 节（历史排查）；现行不需要授权，见第 00 节
