# 詩律約束求解 Poetry Meter Solver

文法展開 + 動態規劃的詩行生成器：詞性模板展開候選句型，DP 在英文範例詞庫上求解同時滿足音節數、重音格律（抑揚／揚抑／抑抑揚／揚抑抑／自由）與行尾押韻約束的最佳詩行，並組裝 ABAB／AABB／ABBA／AAAA 韻式詩節。

## 功能
- 格律、音節數、韻式、主題（夜／海／自然／愛）加分、嚴格／容許破格
- 單行模式可指定模板與韻腳；顯示重音標記（˘ ´）與 DP 計數的合法行數
- 無解時明確提示（例如格律與音節數不相容）
- `window.__app`：`solveLine / solveStanza / countSolutions / validateLine / expandGrammar` 等

單一 `index.html`、零外部相依，zh-Hant 介面（詩句為英文範例詞庫）。

## 免責聲明
非營利教育用途之教學模型；詞庫、重音與韻腳標註為示意範例，不代表完整英文詩律學。
