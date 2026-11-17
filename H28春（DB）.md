# 1周目

| 設問 | あなた | 模範解答 | 判定 |
|---|---|---|---|
| 1 a | 販売時単価 | 販売時単価 | ◯ |
| 1 b | ← | ← | ◯ |
| 1 c | ← | ← | ◯ |
| 2 d | LEFT OUTER JOIN | LEFT OUTER JOIN | ◯ |
| 2 e | ST.店舗ID=SS.店舗ID | ST.店舗ID = SS.店舗ID | ◯ |
| 2 f | ST.商品ID=SS.商品ID | ST.商品ID = SS.商品ID | ◯ |
| 3 g | ORDER BY SF.店舗ID | **ORDER BY SF.売上年月 DESC, SF.店舗ID ASC, 平均在庫数量 DESC** | ✕ |
| 4(1) | α | α | ◯ |
| 4(2) | 確認時分秒を追加する | **在庫数量を記録していない日の商品の在庫数量を実績から導出したデータ** | ✕ |