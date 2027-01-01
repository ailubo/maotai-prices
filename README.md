# maotai-prices — 飞天茅台散瓶批价追踪

> AI agent 操作手册。每日更新源为今日酒价公众号。数据统计以 `scripts/verify_data.py` 实测为准，勿手填。

> **2026-10-31 修复**：9 月 28 日已按公众号原文及前后日全品类连续性核实补齐，保留原表头 9 月 27 日与发布日归属依据。旧 LRN-20260928-001 的“待裁决”是当时状态，最新处置见[原文核验与修复记录](sources/2026-09-28-review/README.md)。例行缺口核查默认截至北京时间昨天；今天未收录输出 `pending_today=1`，不触发历史缺口 GAPS。晚检未发布、抓取或解析失败的既有告警继续执行。

## 文件结构

### 数据文件

| 文件 | 格式 | 用途 | 何时修改 |
|------|------|------|---------|
| `data.json` | JSON | 2026 年起的连续茅台价格 | 每日追加 |
| `all_prices.jsonl` | JSONL | 2026 年起的连续全品类酒价 | 每日追加 |
| `data-2021.json` | JSON | 2021 茅台价格（10点；OCR核心价） | 历史回填 |
| `all_prices-2021.jsonl` | JSONL | 2021 全品类酒价（1880行；布局感知OCR补入） | 历史回填 |
| `core_prices-2021-ocr.jsonl` | JSONL | 2021 OCR 核心飞天行（复核用） | 历史回填 |
| `all_prices-2021-ocr.jsonl` | JSONL | 2021 OCR 全品类行（复核用） | 历史回填 |
| `data-2022.json` | JSON | 2022 茅台价格（14点；10点OCR+4点HTML） | 历史回填 |
| `all_prices-2022.jsonl` | JSONL | 2022 全品类酒价（3360行；2130行OCR+1230行HTML） | 历史回填 |
| `core_prices-2022-ocr.jsonl` | JSONL | 2022 OCR 核心飞天行（复核用） | 历史回填 |
| `all_prices-2022-ocr.jsonl` | JSONL | 2022 OCR 全品类行（复核用） | 历史回填 |
| `data-2023.json` | JSON | 2023 茅台价格（12点） | 历史回填 |
| `all_prices-2023.jsonl` | JSONL | 2023 全品类酒价（3871行） | 历史回填 |
| `data-2024.json` | JSON | 2024 茅台价格（13点） | 历史回填 |
| `all_prices-2024.jsonl` | JSONL | 2024 全品类酒价（3718行） | 历史回填 |
| `data-2025.json` | JSON | 2025 茅台价格（189点） | 批量回填 |
| `all_prices-2025.jsonl` | JSONL | 2025 全品类酒价（47774行） | 批量回填 |
| `scripts/2025-backfill/state-2025.json` | JSON | 2025 回填断点续传状态 | 已归档 |
| `regenerate.py` | Python | 一键重生成所有 MD（data.json → 月报+总览） | 改 data.json 后必跑 |

### 生成文件（regenerate.py 自动产出）

| 文件 | 说明 |
|------|------|
| `2026/2026-{MM}.md` | 按月明细表 |
| `2026总览.md` | 年度全表 |

### 脚本

| 文件 | 用途 | 用法 |
|------|------|------|
| `scripts/daily_update.sh` | **每日更新顶层 runner**（推荐入口） | `bash scripts/daily_update.sh [--expect-date YYYY-MM-DD] [--skip-push]` |
| `scripts/lib_resolve_node.sh` | 旧工具的托管 Node 运行时动态解析 | 供仍使用 Node 的工具调用 |
| `scripts/test_resolve_node.sh` | 上者的**回归测试**（19 例，含判别用例） | `bash scripts/test_resolve_node.sh`（期望 ALL PASS） |
| `scripts/fetch_latest_wechat_album_item.sh` | Ego 读取公开专辑并核实倒序 | 无参数返回最新一篇，传入 1–10 返回相应篇数 |
| `../wechat-article-fetcher/scripts/fetch_wechat_ego.py` | Ego 读取公开文章并交回正文原始 HTML | 每日 runner 调用，需保留同级采集器和本机 Ego CLI |
| `scripts/verify_data.py` | 数据缺口核验（日历默认截至北京时间昨天；两文件一致性仍检查今日） | `python scripts/verify_data.py [--quiet] [--date YYYY-MM-DD]`，显式日期含当日 |
| `scripts/test_verify_data.py` | 缺口与当天待采集的回归检查 | `python -m unittest discover -s scripts -p test_verify_data.py -v` |
| `parse_daily.py` | 解析文章→硬校验→原子落盘 | 由 runner 调用（env: MAOTAI_MD_PATH/MAOTAI_EXPECT_DATE） |
| `batch_extract_all.mjs` | Light 模式批量提取 | `node batch_extract_all.mjs [--year YYYY] <links.json>` |
| `scripts/2025-backfill/` | 历史回填一次性工具 | 仅审计/重跑 2021-2025 存档时使用 |
| `archived/batch_extract_prices.mjs` | 旧版（仅茅台），已归档 | 不再使用 |

### 数据源

| 目录 | 说明 |
|------|------|
| `sources/jinri-jiujia-wechat-links/` | 今日酒价公众号链接采集 |
| `sources/jinri-jiujia-wechat-links/2025-links.csv` | 2025 年已验证链接（214篇） |
| `sources/停更例外.md` | 公众号停更日清单（已全量核验，勿随手添加） |

## 命名约定

```
连续日更：data.json, all_prices.jsonl
特定年：  data-YYYY.json, all_prices-YYYY.jsonl, state-YYYY.json
```

日更按北京时间选年度合集。每年从「今日酒价」首篇文末核验合集，维护 `scripts/fetch_latest_wechat_album_item.sh` 的年份映射。未配置时报发现失败。月报写到对应年度目录，年度总览分开生成。

[2027 年首篇](https://mp.weixin.qq.com/s/v0qyIYdrWYvyDBlTOZQpig)收录于[2027年酒价](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=Mzk0NzI1MjY4Ng==&action=getalbum&album_id=4850392056835735555)。1 月 1 日主报价仍为 26 年飞天。取 53 度 500ml 同年款散、原两行，在当年款首次出现前沿用上年款。缺一行、同款价格冲突、当年款已收录后消失均拒收。2027 年起年款写入 vintage 和备注。

## 2025 数据频率

`今日酒价` 在 2025 年中切换发布频率：1-4 月基本每月 10 日一篇，6 月进入过渡期，7 月 4 日起转为逐日发布。因此 `data-2025.json` 上半年只有月度颗粒度是源头限制，不是抓取漏项；真正接近日频的数据从 2025-07 开始。链接错指 2026 文章的记录见 `sources/jinri-jiujia-wechat-links/2025-wrong-links.md`。

## 2021-2024 历史回填

2021-2024 已使用 `wechat_mp_fastpath.mjs` 存档到 `sources/jinri-jiujia-wechat-links/YYYY-md/`。2021 全年和 2022-01 至 2022-10 的旧文章是图片型正文，没有 HTML 表格；核心飞天散瓶/原箱价通过 Windows OCR 从长图补入 `data-2021.json` / `data-2022.json`，全品类 OCR 行已按原文表头区分 `原箱价/散瓶价` 与 `昨日行情/今日行情` 后补入 `all_prices-2021.jsonl` / `all_prices-2022.jsonl`，OCR 中间文件在 `sources/jinri-jiujia-wechat-links/YYYY-ocr/`。2022-11 起、2023、2024 为 HTML 表格，可抽取到 `data-YYYY.json` 和 `all_prices-YYYY.jsonl`。当前仓库没有 `2020-links.json/csv`。

OCR 全品类数据按“尊重原表、最小清洗”处理：2021 图片表中的 `飞天(2019/2020/2021)` 已按表头拆为 `19/20/21年飞天(原/散)`，43 度规格单独命名为 `20年43度飞天(原/散)`，避免与 53 度飞天混在一起。审计重复时不要只按 `date/category/product` 分组；同名下可能有不同规格，少数源表本身还存在同名同规格但不同价格的行，例如 2022 赊店系列 `元青花 52%vol500ml` 同日有 275 和 105 两档，仓库保留原文行，不凭空改名。

## 更新流程

### 日常更新（自动化，每天 14:00 首检 + 20:30 补检）

**统一入口**：`scripts/daily_update.sh`（确定性状态机，机器可判）：

```bash
bash scripts/daily_update.sh
# 输出 STATUS=<state>，state ∈ {
#   SUCCESS                  完整更新并推送成功
#   VERIFIED_NOT_PUBLISHED   专辑可达且倒序成功，但今天文章尚未发布（正常跳过，不写数据）
#   STALE_NO_PUBLISH         最新文章落后 ≥2 天（异常，需人工核查）
#   DISCOVERY_FAILED         专辑页/文章抓取失败（基础设施故障，需告警）
#   FETCH_FAILED / PARSE_FAILED / COMMIT_FAILED / PUSH_FAILED
#   ALREADY_EXISTS           当天数据已存在（幂等）
# }
```

- 只有 `SUCCESS` 与 `VERIFIED_NOT_PUBLISHED` 属正常结果；其余均为失败，须告警/人工介入
- 14:00 首检：文章通常 19-20 点发布 → 大概率返回 `VERIFIED_NOT_PUBLISHED`（正常）
- 20:30 补检：文章已发布 → 抓取→解析→重建→推送
- 补录历史日期：`bash scripts/daily_update.sh --expect-date=2026-08-10`（正文日期必须精确匹配才落盘）

**缺口口径（2026-10-31）**：不带 `--date` 的例行核查只把昨天及更早、未列停更例外的缺失日期计入 `missing`；今天未收录只标为待发布/待采集，`pending_today=1` 不是停更豁免。今日已有核心数据但全品类缺失仍报 `JSONL_GAP`。runner 在解析成功后显式传入 `--date "$EXPECT_DATE"`，继续严格检查该日；20:30 的 `VERIFIED_NOT_PUBLISHED` 及失败状态仍沿现行任务书告警。不要为了消掉 GAPS 把真实缺口加入停更例外。

**历史补录限制**：runner 的 `--expect-date=...` 只约束所抓文章的日期，发现阶段仍只找最新文章，并不会搜索历史日期。不能用它直接找回 9 月 28 日，也不能把标题/表头日期冲突普遍放行；历史补录先定位原文并核身份，冲突须定点核验和留痕。

**手动单步（不推荐，仅排障）**：
```bash
bash scripts/fetch_latest_wechat_album_item.sh          # 1. 拿最新文章 title+link
MAOTAI_MD_PATH=/tmp/baoyu_today.md MAOTAI_EXPECT_DATE=$(date +%F) \
  python parse_daily.py                                  # 2. 解析+硬校验+原子落盘
python regenerate.py                                     # 3. 重建报告
python scripts/verify_data.py --quiet                    # 4. 缺口核查（0=无缺口）
```

**兜底搜索**：`WebSearch "今日酒价 飞天茅台散瓶"` + `site:cls.cn "飞天茅台" "批价"`（仅当抓取通道全挂时）

### 批量回填（按需，light 模式）

```bash
# 当前年（2026）
node batch_extract_all.mjs sources/.../2026-links.json

# 历史年份
node batch_extract_all.mjs --year 2025 sources/.../2025-links.json

# 输出自动命名：data-2025.json + all_prices-2025.jsonl
```

### 善后（精确暂存，勿用 git add -A）

```bash
python regenerate.py
git add data.json all_prices.jsonl "2026/2026-$(date +%m).md" "2026总览.md" sources/
git commit -m "更新: YYYY-MM-DD"
git push origin main
git fetch origin main && git rev-parse HEAD && git rev-parse origin/main  # 两 SHA 必须一致
```

## 防静默失败防线（2026-08-12 事故后建立）

| 防线 | 工具 | 说明 |
|------|------|------|
| CDP about:blank 探测 | `fetch_latest_playwright.cjs` | 打开后校验 URL host=mp.weixin.qq.com，否则判失败 |
| 倒序真伪校验 | 同上 | 点击前后比较首篇 data-link，前3篇必须严格倒序 |
| 解析硬校验 | `parse_daily.py` | 正文日期精确匹配期望日、核心两价在 1000~6000、产品数 ≥50、核心产品必在；不满足不落盘 |
| 原子写入 | 同上 | 临时文件 + os.replace，崩溃不产生半完成态 |
| 缺口自动检测 | `scripts/verify_data.py` | 日历 vs data.json vs jsonl 三向对比；停更例外见 `sources/停更例外.md` |
| 资源清理 | 三个 fetch 脚本 | 锁带 PID 陈旧检测；异常/信号均释放浏览器+锁 |
| 运行时前置校验 | `daily_update.sh` / `fetch_latest_wechat_album_item.sh` | 启动即校验 node 可执行；缺失给明确报错，不再以空 stderr 静默下沉（2026-09-12 事故后加） |

### 2026-09-12 事故：运行时版本漂移（已修复）

以下是旧 Playwright 链路的历史记录。自 2026-11-25 起，14:00 和 20:30 任务的专辑发现、正文抓取和异常核查均用 Ego。原有 Playwright 脚本仅供历史回溯。

- **现象**：默认入口连续两次 `STATUS=DISCOVERY_FAILED`，且错误摘要为空（静默失败）
- **根因**：宿主于 2026-09-11 17:09 将托管 Node 由 `22.22.2-2` 重新版本化为 `22.22.2-3`，
  而 `daily_update.sh` 与 `fetch_latest_wechat_album_item.sh` 硬编码了旧版本路径 →
  node 调用 exit 127；又因 `fetch_latest_wechat_album_item.sh` 末尾写了 `2>&1`，
  错误文本混入 stdout 被 `DISCOVERY_JSON` 吞掉，上层 stderr 为空 → 告警无正文
- **修复**：① 抽出 `scripts/lib_resolve_node.sh` 做动态解析；② 两处默认值改为调用解析函数；
  ③ 移除 `2>&1` 使错误回到 stderr；④ 两个脚本加 node 可执行前置校验
- **教训**：脚本中**不得硬编码宿主托管运行时的版本号**；子脚本的 stderr 必须透传，
  否则上层无法区分"未发布"与"无法观测"

## 信号规则

🔴 = 散瓶 < 当期指导价 | 🟡 = 指导价~1800 | 🟢 = >1800

指导价：1499 (2026/1/1~3/30) → 1539 (2026/3/31起)

## 注意事项

- **改 data.json 后必须跑 `python regenerate.py`**
- **Node 运行时（2026-09-12 起改为动态解析）**：托管 node 位于 `~/.workbuddy/binaries/node/versions/<ver>`，**宿主会重新版本化该目录**（如 2026-09-11 由 `22.22.2-2` → `22.22.2-3`）。脚本统一通过 `scripts/lib_resolve_node.sh` 的 `resolve_node_bin` 解析，优先级：`NODE_BIN` 环境变量 → `versions/current`（软链或内含版本号的普通文件）→ `versions/` 下 mtime 最新目录 → PATH 的 `node`。`versions/current` 的内容只取首行、去首尾空白并限定 `[A-Za-z0-9._-]` 字符集，软链分支拒绝含 `..` 的目标（⚠️ 这属输入规范化，**不是完整的目录越界防护**，勿当作安全边界）；第 3 层会逐个目录找可执行 node，不会因最新目录不可用就整层放弃；第 3 层**排除 `current` 自身**（否则指向 versions 之外的软链 `current` 会被重新枚举回来、绕过上面的 `..` 拒绝），读 `current` 内容的第 2 层则**只认普通文件、不跟随软链**（防同一个软链跨层被接受）。改动解析器后必须跑 `bash scripts/test_resolve_node.sh`。**禁止在脚本/文档中硬编码版本号**，否则宿主升级运行时即断链（exit 127 → `DISCOVERY_FAILED`）
- 🔴 **`$VAR` 后面紧跟中文标点/汉字必须写 `${VAR}`**（2026-09-12 实测）：本机 bash 3.2.57 会把多字节字节**并进变量名**，`set -u` 下直接 `unbound variable` 当场致命、无 `set -u` 则**静默吞掉变量值与后一个字符（退出码仍 0）**。自查命令：`grep -nE '\$[A-Za-z_][A-Za-z0-9_]*[^ -~]' scripts/*.sh`（期望零命中；注释行不算），扫描时须排除注释
- **`batch_extract_all.mjs` 需要 `puppeteer-core`**（`bun install`）
- **Chrome 路径**：默认 `C:/Program Files/Google/Chrome/Application/chrome.exe`，可通过 `CHROME_PATH` 环境变量覆盖
- **Chrome Profile**：Mac 默认 `~/Library/Application Support/baoyu-skills/chrome-profile`，Windows 默认 `C:/Users/PC/AppData/Roaming/baoyu-skills/chrome-profile`
- **state 文件**：自动创建，用于断点续传，不要手动删除（除非想重新全量抓取）
