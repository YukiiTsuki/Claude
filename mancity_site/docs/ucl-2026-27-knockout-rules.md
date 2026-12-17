# 2026/27 歐冠淘汰階段規則（參考資料）

整理日期：2026-12-17。來源是多個搜尋結果摘要的交叉比對；當時 UEFA 官方規章頁面無法直接開啟，
「籤表配對」一項未能以官方原文確認。

## 規則

| 項目 | 規則 |
|---|---|
| 聯賽階段排名 | 第 1–8 名直接晉級 16 強；第 9–24 名踢附加賽；第 25–36 名淘汰 |
| 附加賽分組 | 第 9–16 名為種子隊，對上第 17–24 名的非種子隊 |
| 主客場 | 兩回合制（決賽除外），排名較高的球隊次回合在主場；16 強、八強、四強依同樣原則（2025/26 起） |
| 總比分打平 | 無客場進球規則，延長賽後仍平手則 PK 大戰 |
| 對戰路線 | 依聯賽階段排名預先排好籤表（例：第 9/10 名對第 23/24 名、第 11/12 名對第 21/22 名、第 13/14 名對第 19/20 名、第 15/16 名對第 17/18 名），抽籤只決定組內對手 |
| 本季新規則 | 黃牌停賽門檻由 3 張提高到 4 張；球場時鐘可顯示比賽剩餘時間 |

## 日期

| 項目 | 日期 |
|---|---|
| 聯賽階段最後兩輪 | 第 7 輪 2027/1/19–20、第 8 輪 1/27（36 隊同時開踢，英國日期） |
| 附加賽抽籤 | 2027/1/29 |
| 附加賽 | 首回合 2/16–17、次回合 2/23–24 |
| 16 強／八強／四強抽籤 | 2/26 |
| 16 強 | 3/9–10、3/16–17 |
| 八強 | 4/6–7、4/13–14 |
| 四強 | 4/27–28、5/4–5 |
| 決賽 | 6/5（週六），馬德里 Metropolitano；台灣時間約週日 03:00 開踢 |

## 網頁現況（對照）

- 兩回合、總比分、晉級／淘汰標示、延長賽、PK 都已支援（`fetch_data.py` 的 `add_aggregates`）
- 附加賽和淘汰賽在週二、週三晚上踢，台灣週三、週四 08:30 的 cron-job.org 排程接得到
- 決賽在 6 月：cron-job.org 的月份條件需包含 6 月，`fetch_data.py` 每次會抓到 6 月的賽程

## 來源

- [2026/27 Champions League: Teams, dates, draws, format, final (UEFA)](https://www.uefa.com/uefachampionsleague/news/02a6-20d57cfcd03e-407c22a7f465-1000--2026-27-champions-league-teams-dates-draws-format-final/)
- [2026–27 UEFA Champions League knockout phase (Wikipedia)](https://en.wikipedia.org/wiki/2026%E2%80%9327_UEFA_Champions_League_knockout_phase)
- [Article 19 Draw system – knockout phase (UEFA regulations 2026/27)](https://documents.uefa.com/r/Regulations-of-the-UEFA-Champions-League-2026/27/Article-19-Draw-system-knockout-phase-Online)
- [UEFA change home advantage in Champions League knockouts (ESPN)](https://global.espn.com/football/story/_/id/45431347/uefa-change-home-advantage-champions-league-knockouts)
- [UEFA confirms rule changes on bookings and timekeeping (Inside World Football)](https://www.insideworldfootball.com/2026/08/06/uefa-confirms-rule-changes-on-bookings-and-timekeeping-in-champions-league/)
- [Champions League: a reminder of how the new format works (ESPN)](https://www.espn.com/soccer/story/_/id/46270546/champions-league-draw-how-new-format-works)
- [UEFA Champions League 2026-27 Qualification: Points & Rules (Sportsdigest)](https://sportsdigest.in/uefa-champions-league-2026-27-qualification/203474/)
- [Groundhopper: 2026-27 Champions League schedule](https://groundhopperguides.com/2026-27-champions-league-schedule/)
