# 烽火守城｜樂 Sir 版

以 [kevintngo/Cinderwatch](https://github.com/kevintngo/cinderwatch) 為基礎的繁體中文個人版本，保留原版塔防玩法及 3D 視效。

- 自動守城、隨時接管與交回控制權。
- 主要 HUD、塔名稱、地區名稱、建造／升級／出售、操作提示繁體中文；部分敵人描述保留英文。
- 中文字形使用瀏覽器原生字體繪製，數字及英文保留原像素風。
- 樂 Sir 說明面板；開啟時暫停，關閉後恢復原狀態。
- 個人版最高波數／靜音設定使用獨立儲存鍵，不與原版混用。

## 使用

下載儲存庫後直接打開 `index.html`，不需安裝依賴。鍵盤 C 交接指揮、P 暫停、Tab 切速、1–4 選塔、U 升級；出售需二次確認。觸控可拖曳及雙指縮放。

## 重建

```sh
python3 tools/build.py
```

修改 `src/` 後重建，`index.html` 是供直接開啟／靜態託管的單檔成品。

## 授權及來源

原作 Copyright (c) 2026 kevintngo，MIT；保留 `LICENSE`。Three.js r170 授權見 `vendor/LICENSE-three.txt`。原作說明及測試工具見 `UPSTREAM_README.md`。

本版本為個人改編，非原作者官方中文版。沒有加入帳戶、模型 API 或學生資料。GitHub 私人儲存庫；未啟用 Pages。
