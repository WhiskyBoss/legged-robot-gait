# 足式機器人步態 Legged Robot Gait

四足／雙足步態的相位協調、足端軌跡、逆運動學與靜態穩定判準互動教學頁。單一自包含 `index.html`，零外部相依（無 CDN／字體／圖片），zh-Hant 介面，行動裝置優先。

## 功能

- **六種步態**：四足 walk／trot／pace／bound、雙足 walk／run，各有目標相位差與預設 duty factor。
- **CPG 耦合振盪器**：每腿一個 Hopf 振盪器，`ṙ = α(μ−r²)r`、`φ̇ = 2πf + K·Σ sin(φⱼ−φᵢ−Δᵢⱼ)`，RK4 積分；可擾動相位觀察重新鎖定，K=0 時無法協調。
- **足端軌跡**：擺動期擺線（cycloid）、支撐期線性後移，著地／離地位置與高度連續。
- **兩連桿 IK**：大腿／小腿各 0.30 m，餘弦定律解析解（膝向前彎），側視圖即時繪製，超出可達範圍自動夾限並標示 reachable。
- **ZMP 與支撐多邊形**：線性倒立擺近似 `p = x_com − (z_com/g)·ẍ_com`（另含多質點一般式 `zmpMulti`）；支撐多邊形為著地足端凸包（Andrew monotone chain），穩定裕度為 ZMP 到多邊形邊界的帶號距離，兩足以下退化為線段／點距離（動態穩定步態靜態判準不通過）。
- **即時圖表**：俯視圖（支撐多邊形＋CoM＋ZMP）、側視圖（軌跡＋IK）、Hildebrand 相位圖與整週期裕度曲線、最小裕度與靜態穩定時間比。
- 可調：步頻、步長、抬腳高度、duty factor、重心側移（sway）、CPG 耦合強度；播放／暫停／單步／擾動／重置。
- `window.__app` 暴露核心函數（`footTrajectory`、`ik2`/`fk2`、`convexHull`、`supportMargin`、`zmpLIPM`、`zmpMulti`、`createCPG`/`stepCPG`/`phaseError`、`gaitStability` 等）供測試。

## 免責聲明 Disclaimer

本網站為非營利教育用途之教學模型與示意模擬。步態、ZMP 與穩定裕度計算均為簡化近似（忽略腿部質量、足端打滑、機身姿態動力學、地面柔順性；質心加速度經夾限處理），不構成機器人設計、控制或安全建議。實機開發請諮詢專業工程人員並進行完整動力學分析與安全測試。
