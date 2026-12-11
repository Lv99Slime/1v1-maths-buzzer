# Game-Anything → 1v1 Maths Buzzer（設計筆記）

來源：https://github.com/HKUDS/Game-Anything （harness/skills 內嘅 game design、level design、multi-seat、party game 手冊）

| Game-Anything 原則 | 喺 Buzzer 點用 |
| --- | --- |
| Multi-seat「同時承諾」：每個座位私下鎖定，一齊結算，用同一個狀態計分 | 兩隊同時作答模式：各自鎖定，鎖定後只顯示「已鎖定 ✓」，兩隊都鎖或時間到先一齊揭曉 |
| Sawtooth difficulty：上、跌返一級鞏固、再上，最後一題係唯一最難 | 「由淺入深」改為鋸齒：6 題數框題 = Level 1 2 3 4 3 5 |
| 輸係因為錯誤概念，而且要睇得出點解輸 | `traps` 顯示錯誤概念；數框題／數方塊顯示「多了／少了幾個」；數框題列出單格、兩格、三格或以上各有幾個 |
| Embedded difficulty choice：玩家自己揀搏唔搏，唔使難度選單 | 雙倍卡：搶答／鎖定前押注，啱就 ×2，錯就賠 |
| Ablation veto：規則換走都一樣好玩 = 冇教到嘢 | 數框題每題一定有 3 格或以上嘅長方形，Level 3 起一定有用負數抵銷嘅答案；淨係搵相鄰兩格會數漏 |

## 等式紅綠燈（參考 quoridorgame.com/equation-traffic-light）
- 原版規則：9 格等式，至少一個「=」，每段數值相等，兩個符號唔可以相連；估嘅 9 格唔使成立；燈號判法同 Wordle 一樣（先判綠，剩低嘅先判黃）。
- 課堂玩法（Roy 定）：一塊公開板，兩隊輪流估，所有線索共用；下一條等式由另一隊先估，抵銷先後優勢。
- 計分：兩隊共用步數（預設 6 步），第 k 步估中得 6 − k + 1 分（第 1 步 6 分，第 6 步 1 分）；超時都算用咗一步。雙倍卡只可以喺板上第一次估之前用。
- 曾試過「每步兩隊同時估」：但線索共用之下兩隊太快估中，所以改返輪流。

## 數框題新難度
| Level | 格 | 答案範圍 | 搶答前時間（基準 60 s） |
| --- | --- | --- | --- |
| 1 初級 | 3×4 | 4–7 | 45 s |
| 2 中級 | 4×4 | 6–10 | 60 s |
| 3 高級 | 4×5，有負數 | 8–13 | 75 s |
| 4 專家 | 5×5，負數＋缺格 | 10–16 | 90 s |
| 5 大師 | 5×6，負數＋缺格 | 13–20 | 105 s |

## 本機安裝 Game-Anything（Mac）
```sh
git clone https://github.com/HKUDS/Game-Anything.git ~/Mini_Roy/game-anything
cd ~/Mini_Roy/game-anything && npm install
bash scripts/install.sh <你的 Claude Code／Codex 工作區>   # 把 ga CLI 同 skills 裝入工作區
```
