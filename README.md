# itri_fleet_database

車隊系統的資料庫:存什麼、存多久、怎麼查。用 PostgreSQL。

## 目錄

- [這個倉庫在整套系統的位置](#這個倉庫在整套系統的位置)
- [檔案](#檔案)
- [有哪些資料表](#有哪些資料表)
- [資料生命週期](#資料生命週期)
- [要準備多少空間](#要準備多少空間)
- [怎麼查資料](#怎麼查資料)
- [資料庫斷線會怎樣](#資料庫斷線會怎樣)
- [測試](#測試)

## 這個倉庫在整套系統的位置

| 倉庫 | 內容 |
|---|---|
| [itri_fleet_guide](https://github.com/Kuohsuanyu/itri_fleet_guide) | 使用說明,先看這個 |
| [itri_fleet_server](https://github.com/Kuohsuanyu/itri_fleet_server) | 車隊連結:接收資料、登記車輛、警報 |
| **itri_fleet_database** | 資料庫(這裡) |
| [itri_fleet_dashboard](https://github.com/Kuohsuanyu/itri_fleet_dashboard) | 儀表板網頁 |
| [itri_fleet_agent](https://github.com/Kuohsuanyu/itri_fleet_agent) | 車端程式 |

不用單獨安裝。跟 `itri_fleet_server` 放在同一層,伺服器啟動時會自己載入、建立資料表。

## 檔案

| 檔案 | 內容 |
|---|---|
| `itri_db/schema.sql` | 所有資料表。每次啟動都會執行,重複執行不會出錯 |
| `itri_db/db.py` | 連線、每日分區、到期壓縮與刪除、磁碟保護 |
| `itri_db/history.py` | 寫入緩衝、時間校正、歷史查詢 |
| `queries.sql` | 十組現成查詢,用 pgAdmin 打開 |
| `tests/test_lifecycle.py` | 生命週期測試 |

## 有哪些資料表

| 資料表 | 內容 | 保留 |
|---|---|---|
| `topic_samples` | 車子送來的每一筆原始資料,按天分區 | 31 天 |
| `telemetry` | 電量、速度等共通欄位,每秒一筆,按天分區 | 31 天 |
| `topic_rollup` | 到期資料的 10 分鐘摘要 | 1 年 |
| `topic_catalog` | 每台車送過哪些 topic、最後的值 | 永久 |
| `events` | 上下線、錯誤、登記、撤銷 | 永久 |
| `alerts`、`alert_rules` | 警報紀錄與規則 | 永久 |
| `robots`、`enroll_tokens` | 車輛名冊;帳密只存雜湊值 | 永久 |

## 資料生命週期

```
第 0 天 ───────── 第 31 天 ─────────────────────── 第 365 天
  完整原始資料    │  每 10 分鐘一筆(平均/最小/最大)   │  刪除
                  └ 這天先壓縮,再把原始資料整天刪掉
```

壓縮和刪除在同一個交易裡,不會發生「刪了但摘要沒寫進去」。
只有數值會壓縮;文字(模式、錯誤代碼)到期就刪,狀態變化另外記在 `events`。

在 `itri_fleet_server/config.yaml` 修改,重啟生效:

```yaml
database:
  retention_days: 31     # 完整資料保留幾天
  rollup_days: 365       # 摘要保留幾天,0 = 不留摘要
  disk_warn_pct: 15.0    # 剩餘空間低於 15% 記錄警告
  disk_critical_pct: 5.0 # 低於 5% 提早處理最舊的一天
```

## 要準備多少空間

用模擬的 DD-M 底盤估算:每台約 17 個欄位、每秒 15 筆,**一個月約 6.6 GB**。
20 台保留 31 天大約 140 GB。實際大小以管理頁「系統」顯示的為準。

要省空間,最有效的是在車上少選幾個一直在變的欄位,其次是縮短 `retention_days`。

## 怎麼查資料

- **網頁:** 管理頁 → Topic → 圖表 / 下載 CSV。
- **pgAdmin:** 打開 `queries.sql`,游標放在某一段按 F5。
- **時間欄位:** 跨車比對事故用 `recv_ts`(伺服器收到的時間),
  單一台車的走勢用 `ts`(校正過的車輛時間)。

## 資料庫斷線會怎樣

即時畫面照常。新資料先存在伺服器記憶體,連回來自動補寫。
斷線超過 5 分鐘會停止向外部監測報到,由它通知你。

## 測試

需要一個可以隨意寫入的空資料庫:

```bash
ITRI_TEST_DSN=postgresql://itri@127.0.0.1:5432/itri_test python tests/test_lifecycle.py
```
