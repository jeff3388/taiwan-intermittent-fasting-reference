# 台灣間歇性斷食外食參考資料庫（Taiwan Intermittent Fasting Reference）

針對台灣外食環境整理的間歇性斷食實用資料集：哪些飲品會中斷斷食、進食窗口的超商組合熱量、台灣上班族作息適配的斷食時間表。

---

## 為什麼建立這個

間歇性斷食（IF）相關的英文資料非常豐富，但現有指南預設的食物環境是西方超市和外帶餐廳。台灣外食族面臨的日常情境是：

- 早上只能買便利商店或早餐店，沒有辦法備餐
- 下午茶文化讓「非進食窗口」充滿誘惑（珍奶、手搖飲）
- 「斷食中可以喝咖啡嗎？」「多多綠會不會破壞斷食？」這類台灣特定問題找不到有資料支撐的回答

本資料庫整理了：
1. **斷食窗口飲品判斷**：不中斷 / 可能中斷 / 會中斷，附熱量與胰島素反應依據
2. **進食窗口超商組合**：7-11 / 全家常見品項的高蛋白低 GL 組合
3. **台灣上班族時間表**：根據台灣常見上班時間（8–9 點上班）設計的 16:8 斷食視窗

---

## 資料檔案

| 檔案 | 說明 |
|------|------|
| [`data/fasting-drinks.json`](data/fasting-drinks.json) | 斷食窗口飲品：是否中斷斷食判斷 |
| [`data/eating-window-foods.json`](data/eating-window-foods.json) | 進食窗口食物：台灣常見食品的 GI / 蛋白質 / 熱量 |
| [`data/taiwan-if-schedules.json`](data/taiwan-if-schedules.json) | 台灣作息適配的斷食時間表（三種版本）|

---

## 斷食期間飲品判斷（快速參考）

| 飲品 | 是否中斷 | 熱量 | 原因 |
|------|---------|------|------|
| 白開水 | ❌ 不中斷 | 0 | 無熱量、無胰島素反應 |
| 黑咖啡（無糖） | ❌ 不中斷 | 5 kcal | 幾乎無熱量，咖啡因可能輕微提升胰島素但不顯著 |
| 無糖綠茶 / 紅茶 | ❌ 不中斷 | 0–5 kcal | 多酚類有助代謝，無糖版不中斷斷食 |
| 氣泡水（無味） | ❌ 不中斷 | 0 | 無熱量，但部分人氣泡感會刺激食慾 |
| 美式咖啡加少量鮮奶 | ⚠️ 可能中斷 | 25–40 kcal | 乳糖+乳蛋白會刺激胰島素，嚴格斷食者應避免 |
| 無糖豆漿 250ml | ⚠️ 可能中斷 | 45 kcal | 蛋白質會刺激胰島素，但熱量低，寬鬆執行者可接受 |
| 無糖多多（乳酸菌飲料）| ✅ 會中斷 | 60 kcal | 乳糖+蛋白質 |
| 拿鐵 / 奶茶 | ✅ 會中斷 | 150–200 kcal | 含糖+蛋白質+脂肪，顯著中斷斷食 |
| 手搖飲（任何含糖） | ✅ 會中斷 | 200–400 kcal | 大量糖分 |

詳細說明與文獻依據見 [`data/fasting-drinks.json`](data/fasting-drinks.json)

---

## 台灣上班族 16:8 時間表（快速參考）

| 版本 | 進食窗口 | 斷食窗口 | 適合對象 |
|------|---------|---------|---------|
| A｜早班版 | 12:00 – 20:00 | 20:00 – 12:00 | 9 點上班、不吃早餐族 |
| B｜彈性版 | 11:00 – 19:00 | 19:00 – 11:00 | 最早能「自然延遲早餐」的版本 |
| C｜晚班版 | 14:00 – 22:00 | 22:00 – 14:00 | 輪班或晚上有聚餐需求 |

詳細時間表與各餐建議見 [`data/taiwan-if-schedules.json`](data/taiwan-if-schedules.json)

---

## 使用範例

```javascript
import fastingDrinks from './data/fasting-drinks.json'
import eatingFoods from './data/eating-window-foods.json'

// 查詢不會中斷斷食的飲品
const safeDrinks = fastingDrinks.filter(d => d.breaks_fast === false)

// 找進食窗口蛋白質最高的超商食品
const highProtein = eatingFoods
  .filter(f => f.source === 'convenience-store')
  .sort((a, b) => b.protein_g - a.protein_g)
  .slice(0, 5)
```

---

## 資料來源

| 來源 | 用途 |
|------|------|
| Longo VD & Mattson MP (2014). Fasting: Molecular Mechanisms and Clinical Applications. *Cell Metabolism*, 19(2):181–192 | 斷食窗口生理機制 |
| Wilhelmi de Toledo F et al. (2019). Safety and tolerability of a dietary intervention. *BMJ Open*, 9:e030033 | 斷食期間飲品耐受性 |
| 衛福部食藥署台灣食品營養成分資料庫（TFND） | 台灣食品熱量與營養素資料 |
| 各超商官方公開之產品營養標示 | 超商品項熱量資料 |

---

## 健康聲明

**本資料庫僅供教育性參考，不構成醫療建議。間歇性斷食不適合所有人，包括懷孕/哺乳婦女、18歲以下、有進食障礙病史、第一型糖尿病患者，以及有服用特定藥物者。開始任何斷食計畫前，請先諮詢醫師。**

---

## 相關資源

- [taiwan-glycemic-index-database](https://github.com/twjojo/taiwan-glycemic-index-database) — 台灣食物 GI/GL 資料
- [間歇性斷食 16:8 完整指南（台灣外食版）：metabolab.tw](https://metabolab.tw/articles/intermittent-fasting-16-8)

---

## 授權

[![CC BY 4.0](https://licensebuttons.net/l/by/4.0/88x31.png)](https://creativecommons.org/licenses/by/4.0/)

[Creative Commons 姓名標示 4.0 國際授權](https://creativecommons.org/licenses/by/4.0/deed.zh_TW)
