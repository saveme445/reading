# CO₂ MOPA 論文 v91 — 逐小節圖片清單與來源定位

**盤點基礎：** v90 上傳 Word，修訂版 v91；本清單不等於所有候選圖片已存在。圖像候選依物理資訊量決定，沒有強制每一小節都放圖。

## 優先處理順序

**第一批（先有圖才能交代模型）：** Figure 2-1 振轉／Fermi、2-2 真正使用的 V–V/V–T、2-3 EEDF、2-4 熱流與通量、2-5 transition、Figure 3-1 模型比較、3-2 retarded time。

**第二批（補強研究結果）：** Kumar CO 濃度比較（2.6 或 4.4 擇一）、管與 beam 截面積（2.7）、公開 RF source timeline（3.3）、CERN E/N 五組逐級波形（5.2）。

**已有足夠圖像：** 4.1、4.2、4.3、4.6、5.1。優先修正圖說／來源與解析度，而非再塞圖。

## 全部小節圖片盤點

| 節 | 現有狀態 | 優先 | 建議內容 | 來源／取圖方式 |
|---|---|---|---|---|
| 1.1 | 現有 Figure 1-1 | 中 | 沿用／裁切現有 MOPA 種子與放大示意；目前屬投影片式外觀 | oral PPT 系統總覽；已有 Word 圖片 |
| 1.2 | 尚無 | 中 | 單管 RF、進出口氣體與雷射路徑的幾何示意 | oral PPT 系統／amplifier tube 元件圖；需裁切 |
| 1.3 | 無 | 不需 | 研究目標使用正文即可 | — |
| 1.4 | 無 | 不需 | 章節安排使用文字即可 | — |
| 2.1 | 已有 2.1.1 圖位 | 中 | 使用2.1.1 的能階圖 | Smith–Thomson, Ch. 2 |
| 2.1.1 | Figure 2-1 預留 | 高 | CO₂ normal modes、(100)/(020) Fermi dyad 與 (001) 雷射上能階 | Smith–Thomson (1978), Chapter 2 §2.1；需重製 |
| 2.1.2 | 可沿用 Figure 2-2 | 中 | N₂→CO₂ V–V、He碰撞與V–T傳熱途徑 | Smith–Thomson V–V/V–T 模型；建議由方程繪製 |
| 2.1.3 | 無 | 中 | 不同碰撞通道的 relaxation time 隨溫度變化科學線圖 | 先找 Smith–Thomson rate table 或 GitHub 6T rate source |
| 2.2 | Figure 2-2 預留 | 中 | 對應六溫儲能的通量收支 | 已設圖位 |
| 2.2.1 | 無 | 低 | E_i(T_i)的解析曲線（若確有解說需求） | 由 Eq.(2.1) 唯讀計算；避免重複能階圖 |
| 2.2.2 | Figure 2-2 預留 | 高 | 實際使用八個 V–V／V–T 交換箭頭 | 依 Eqs.(2.7)–(2.8) 原式繪製 |
| 2.2.3 | 無 | 低 | 振動儲能、光子能量與守恆差額的 line-level 圖 | 可併入2.5.1 Figure 2-5 |
| 2.2.4 | Figure 2-2可沿用 | 不需 | 六條方程本身比示意圖有力 | — |
| 2.2.5 | 無 | 低 | 以守恆曲線顯示內部交換抵銷 | 須有可核對後處理資料 |
| 2.3 | Figure 2-3 預留 | 中 | RF–electron–molecule 連動 | 原始放電參考文獻／EEDF 計算 |
| 2.3.1 | 無 | 高 | RF電極、bulk plasma與sheath截面，標明E與電流方向 | oral PPT RF 局部圖；對應公開電漿模型 |
| 2.3.2 | Figure 2-3 預留 | 高 | EEDF 與 CO₂/N₂ 主要激發門檻的有單位線圖 | GitHub boltz-validation／PPT electron kinetics benchmark |
| 2.3.3 | 無 | 低 | 漂移速度／E/N圖已在4.2呈現 | 直接引用 Figure 4-4 |
| 2.4 | Figure 2-4 預留 | 中 | 一維管流及管壁熱交換 | 已設圖位 |
| 2.4.1 | Figure 2-4 預留 | 高 | 管內質量、動量、振動能的入口出口通量 | 根據質量/動量/能量式原創控制體積示意 |
| 2.4.2 | Figure 2-4 預留 | 高 | 管壁傳導/對流熱阻與T_wall、T_g | 核對實際 source term 後重製 |
| 2.4.3 | 無 | 中 | 同一案例沿z的溫度、增益分布與其管平均比較 | GitHub open-flow archive；須同案例 |
| 2.5 | Figure 2-5 預留 | 中 | 光學振轉躍遷 | 已設圖位 |
| 2.5.1 | Figure 2-5 預留 | 高 | P(20)/R(26) rotational line、population inversion、線寬 | Smith–Thomson / P(20) 光譜來源，核對原數據 |
| 2.5.2 | 無 | 中 | I(z,τ) 時空傳播或同一光脈衝的 I(τ) 變化 | 可引用第五章已算 waveform；不用新示意圖 |
| 2.5.3 | 無 | 低 | Frantz–Nodvik 與6T單線相同輸入極限比較 | 需真正執行一致輸入 benchmark 才能放 |
| 2.5.4 | Figure 1-1可引用 | 中 | 逐級入射/出射與管間光學手遞 | oral MOPA 概念局部截取；優先文字 |
| 2.6 | 無 | 高 | Kumar CO concentration vs time，實驗點與反應模型線圖 | GitHub co2-chemistry-ode-v0/chemistry/co2_dissociation_0d |
| 2.7 | 無 | 高 | tube radius vs beam radius 面積及平均區域截面圖 | 根據光學交互作用面積定義繪圖；避免自稱徑向已耦合 |
| 2.8 | 無 | 不需 | 模型理論串接以正文整理即可 | — |
| 3.1 | 可沿用 Figure 3-1 | 中 | 一維網格及保守變數標註 | 第3章既有模式比較圖位 |
| 3.2 | Figure 3-1 預留 | 高 | Euler、strict-isobaric、0D 的條件/自由度比較 | 只用正確方程，不貼整張 PPT |
| 3.2.1 | 可沿用 Figure 3-3 | 中 | Euler控制體積及通量結構 | Figure 3-3 (a) |
| 3.2.2 | Figure 3-1 預留 | 中 | 定壓熱膨脹導致rho(z)、u(z)的解析剖面 | 加熱管流解析條件，勿將示意當驗證 |
| 3.2.3 | Figure 3-1 可沿用 | 低 | 零維control-volume與1D流通量比較 | 現有三模型比較圖 |
| 3.3 | 無 | 高 | 已公開 RF source time history、inlet/outlet條件、輸入pulse timeline | 從特定已公開案例的manifest唯讀重畫 |
| 3.4 | Figure 3-2 預留 | 高 | laboratory t與retarded time τ的同一脈衝示意 | 由τ=t−z/c精確繪製 |
| 3.5 | Figure 3-3 已有 | 高 | 現有MUSCL interface / HLLC 三波示意 | 本稿原創 Figure 3-3；已保留 |
| 3.6 | 可沿用 Figure 5-1 | 中 | 各管光路串聯與多級波形變化 | 第五章真實計算圖 |
| 3.7 | 無 | 不需 | 方法章用測試規格表，結果集中第四章 | — |
| 4.1 | Figure 4-1 / 4-2 已有 | 已足夠 | TLASER gain與pulse benchmark | 已有原始比較圖 |
| 4.2 | Figure 4-3 / 4-4 已有 | 已足夠 | CO₂／N₂激發率、純CO₂漂移／橫向特徵能量 | 本輪已修正子圖、圖說與來源 |
| 4.3 | Figures 4-5–4-9 已有 | 已足夠 | 六溫增益記憶與受控光學負載差異 | 0D matched cases, keep separate from ch5 |
| 4.3.1 | Figures 4-6 / 4-7 已有 | 已足夠 | MP-only vs PP+MP population inversion | 你提供的matched 0D 圖 |
| 4.3.2 | Figures 4-8 / 4-9 已有 | 已足夠 | prescribed returned-light optical loading | 你提供的matched 0D 圖，本輪改單位 |
| 4.4 | 無 | 高 | CO累積與Kumar基準濃度對比曲線 | co2-chemistry-ode-v0, check rate/ODE provenance |
| 4.5 | Figure 4-10 已有 | 中 | Gaussian contact wave numerical vs analytical profile | fluid_physics_sandbox, open-flow-validation；若原始結果存在才補 |
| 4.6 | Figure 4-11 已有 | 已足夠 | Sazhin 3D vs 1D downstream profiles | 已放公開來源曲線 |
| 5.1 | Figure 5-1 / 5-2 已有 | 已足夠 | 十六管波形、stage gain、FWHM和peak shift | 原始oral數據；同一條件需核對 |
| 5.2 | Figure 5-3 已有 | 高 | E/N=10–50 Td 的逐級能量曲線與16管輸出波形 | CERN: mita_pa3_periodic16_en{10,20,30,40,50}_n5_c250_v1/waveforms.npz；本對話尚未收到 |
| 5.3 | 無 | 不需 | 以結果比較段落歸納即可 | — |
| 6.1 | 無 | 不需 | 結論用直接敘述，不需新增圖 | — |
| 6.2 | 無 | 不需 | 限制由正文或簡表說明 | — |
| 6.3 | 無 | 不需 | 未來方向使用文字即可 | — |

## 圖號核對結果

- 第 1 章：Figure 1-1 至 1-1，已依圖說在正文出現順序連續。
- 第 2 章：Figure 2-1 至 2-5，已依圖說在正文出現順序連續。
- 第 3 章：Figure 3-1 至 3-3，已依圖說在正文出現順序連續。
- 第 4 章：Figure 4-1 至 4-11，已依圖說在正文出現順序連續。
- 第 5 章：Figure 5-1 至 5-3，已依圖說在正文出現順序連續。
- 因正文已有 Figure 2-1 至 2-5、3-1 至 3-3 的預留圖號，新增資料圖應於**定稿插入時**統一重新編號，避免現在出現未填內容的圖號。
- Figure 4-3 已更正 X₄（左上）、X₃（右上）、X₂（左下）；Figure 4-4 已更正純 CO₂ 電子漂移／橫向特徵能量量測來源。
- 第四章的 0D 圖保留在 §4.3；第五章維持十六管光學結果。
- **高風險未解：** Figure 1-1 外觀仍像簡報；Figure 4-5 左圖兩組溫度子圖的可讀性偏低；Figure 5-1 有絕對強度的證據仍待同一 case 原始資料核對。

## 取圖原則

1. 量測和模擬線圖優先提供真實物理量及單位，嚴禁用示意圖替代驗證結果。
2. 正文已充分由方程或簡表說明的區段，不額外插圖。
3. PDF 教科書圖若需使用，優先獨立重繪結構／能階，文字明確引用；不直接當作我們的數據。
4. 5.2 的 CERN `waveforms.npz` 已在你的終端確認存在，但在未提供檔案前，這份 Word 不增畫任何猜測曲線。