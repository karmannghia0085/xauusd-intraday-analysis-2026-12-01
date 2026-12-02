# 09_intraday_sessions — 日中セッション別 環境認識・振り返り・トレードプラン記録

このディレクトリは、XAUUSD（MT5 `GOLD_USD` / MT4 `XAUUSD.tc`）を対象としたリアルタイムの日中セッション分析（環境認識・前回プランの結果振り返り・直近シグナル検証・トレードプラン更新）を、後から Obsidian で閲覧し、かつ Python 等で定量的に再分析できる形式で時系列保存するためのアーカイブです。

---

## 1. ディレクトリ構成とファイル命名規約

```text
09_intraday_sessions/
├── README.md                                  # 本リファレンス（スキーマ・Type定義）
└── YYYY-MM-DD/
    ├── XAUUSD_YYYY-MM-DD_index.md             # 当日のインデックス・通算戦績・学び・NY追記欄
    ├── 01_HHMM_pre_open_plan.md               # セッション1（寄り前プラン）
    ├── 02_HHMM_tokyo_am_update.md             # セッション2（東京午前振り返り＆更新）
    ├── 03_HHMM_pre_europe_update.md           # セッション3（欧州時間前振り返り＆更新）
    └── signals_and_plan_ledger_YYYY-MM-DD.csv # 当日の全シグナル機械検証台帳（UTF-8 BOM付）
```

---

## 2. YAML フロントマター規約（各セッション MD 共通）

各セッションファイルは以下のフロントマターを持ち、Python（`python-frontmatter` 等）で一括パース可能です。

```yaml
---
date: YYYY-MM-DD
session_seq: 1 | 2 | 3 ...
timestamp_jst: "YYYY-MM-DD HH:MM"
symbol: XAUUSD
source_mt5: "BigBossMuLtd-LIVE1 GOLD_USD"
source_mt4: "TradersTrust-demo2 XAUUSD.tc"
price_bid: 0000.00
h4_trend: DN | UP
h1_trend: DN | UP
m30_trend: UP | DN
m5_trend: UP | DN
m1_trend: UP | DN
tpb_score_buy: 0..6
tpb_score_sell: 0..6
va_if_buy: "..."
va_if_sell: "..."
main_scenario: "A | B | C"
parent_session: "前セッションのファイル名"
---
```

---

## 3. CSV 台帳スキーマ（`signals_and_plan_ledger_YYYY-MM-DD.csv`）

| カラム名 | 型 / 例 | 説明 |
|---|---|---|
| `jst_time` | `2026-11-30 14:19:00` | シグナル確定足（`cc`）の開始時刻（JST）。エントリーは次の足始値 |
| `timeframe` | `M1` / `M5` | 発生時間足 |
| `indicator` | `VisualArrows332` / `TrendPB_F_106` | インジケータ名 |
| `label` | `M1-V009(11/30W)` / `F001(11/30W)` | 週次通し番号ラベル |
| `direction` | `BUY` / `SELL` | 売買方向 |
| `close_px` | float | 確定足終値 |
| `entry_px` | float | 次足始値（実勢建値基準） |
| `ema200_px` | float | シグナル確定足の 200EMA |
| `c200_dist` | signed float | `dir * (close_px - ema200_px)`（`+` なら 200EMA 順方向抜け） |
| `v309_pass` | `True` / `False` | VA 309 Stage 1 通過有無 |
| `htf_pass` | `True` / `False` | HTF（H1方向一致・直前M1逆・200EMA抜け）成立有無 |
| `m5_state` | `M5順` / `M5転` / `M5逆10順` / `M5逆` | VA 332 の M5 状態分類 |
| `range_score` | float | 縮小レンジ点数 `r`（`>= 0.70` で除外） |
| `tpb_score` | int (0-6) | `TrendPB_F_106` 上位点数 |
| `tpb_speed` | float | `TrendPB_F_106` 割り方の速さ（U単位） |
| `classified_type` | `VA_T1..T7`, `VA_TG`, `TPB_T1..T7`, `RAW_V_ONLY`, `M5_RAW_V` | 過去1か月統計に基づく Type 分類 |
| `plan_action` | `ENTRY_WIN` / `ENTRY_LOSS` / `SKIP` / `WATCH_ONLY` | トレードプランに基づく執行判定と結果 |
| `plan_reason` | string | 採用／見送り理由 |
| `mfe_usd` | signed float | 次足始値からの最大順行幅（$） |
| `mae_usd` | signed float | 次足始値からの最大逆行幅（$、負数表記） |
| `hit_plus10_jst` | datetime / 空 | `+$10` 初回到達時刻（JST） |
| `hit_minus10_jst` | datetime / 空 | `-$10` 初回到達時刻（JST） |
| `rule_pnl_usd` | signed float | プラン指定ロスカット／利確ルール適用損益（$） |
| `notes` | string | 補足・振り返りメモ |

---

## 4. 全セッション共通の Type 分類基準（過去1か月検証ベース）

### A. `TrendPB_F_106`（小丸・採用F）の Type 1〜7
* **Type 1**（`点5-6`, `-3.1 < 速 <= -1.5`）：上位順張り・準高速押し割れ（過去1か月勝率 **77.3%** / PF 4.63）
  * **SL**：10分時点で一度もM1終値が200EMAを上回復できず含み損なら撤退 ＋ 最大 `-$7.5`
* **Type 2**（`点5-6`, `速 > 0`）：上位順張り・M5先行回復浅割れ（勝率 **61.1%** / PF 5.57）
  * **SL**：初期 `-$5.5` ＋ `+$3.0` 到達後 `-$1.5` 逆割れで建値撤退
* **Type 3**（`点1-4`, `-3.1 < 速 <= -1.5`）：中下位移行・中速押し割れ（勝率 **68.2%** / PF 3.59）
  * **SL**：戻り高値 `pblow` の `$3.5` 上（または建値 `-$4.0`）
* **Type 4**（`点1-4`, `速 > 0`）：中下位・M5先行回復押し
* **Type 5**（`点1-4`, `速 <= -3.1`）：点数不足・急スパイク割れ
* **Type 6**（`点1-6`, `-1.5 < 速 <= 0`）：**緩慢ジリ割れ型（見送り：勝率 39.7%）**
* **Type 7**（`点0`, 全速度）：**完全逆張り型（即時見送り：勝率 36.8%、深押し）**

### B. `VisualArrowsLitePlain0_332_navf`（矢印・HTF）の VA Type 1〜7 / Type G
* **VA Type 1**（`309通過` × `[M5順]` × `r < 0.70`）：勝率 **73.8%** / PF 3.90
  * **SL**：`sw15` の `$0.5` 外 ＋ 10分順行不全（`+$2` 未満かつ含み損）カット
* **VA Type 2**（`309通過` × `[M5転]` × `r < 0.70`）：勝率 **53.7%**
* **VA Type 3**（`309通過` × `[M5逆]` × `SELL` × `M1終値 > 200EMA`）：天井先行ショート（勝率 **76.9%** / PF 5.14）
  * **SL**：`sw30` の `$1.0` 上（`+$5` 後建値撤退条件あり）
* **VA Type 4**（`309通過` × `[M5逆]` × `SELL` × `M1終値 <= 200EMA`）：200EMA貫通ショート（勝率 **53.3%**）
  * **SL**：初期 `-$5.5〜-$6.0` ＋ **`+$4.0` 到達で建値（`-$0.3`）移動**
* **VA Type 5**（`309通過` × `[M5逆10順]`）：**出遅れ逆張り（見送り：勝率 40.0%）**
* **VA Type 6**（`309通過` × `r >= 0.70`）：**高レンジ往復（見送り：勝率 21.1%）**
* **VA Type 7**（`309通過` × `[M5逆]` × `BUY`）：**急落中逆張り買い（絶対見送り：勝率 0.0%）**
* **VA Type G**（`309不通過` × `[HTF]単独通過`）：上位足押し戻り終わり（勝率 **76.5%**）
