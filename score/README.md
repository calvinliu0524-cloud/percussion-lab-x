# AI 樂譜生成器（score/）

獨立的單頁網頁：上傳 WAV / MP3，或擷取 YouTube 播放中的音訊，自動轉成五線譜。所有運算都在瀏覽器裡完成，音檔不會上傳到任何伺服器。

## 使用方式

- 放上 GitHub Pages 後開啟 `score/index.html`，或在本機執行 `python3 -m http.server`，再開 `http://localhost:8000/score/`。
- 直接雙擊 `index.html` 也能上傳檔案轉譜，但 YouTube 嵌入影片需要用 http(s) 網址開啟。

## 功能

| 功能 | 說明 |
| --- | --- |
| 音訊來源 | WAV／MP3 上傳（拖放或點選）、YouTube（嵌入播放＋擷取分頁音訊）、內建合成範例 |
| 旋律／和聲模式 | Spotify Basic Pitch 神經網路（TensorFlow.js）辨識複音音高；自動判斷調號，分成高音譜＋低音譜，或只保留主旋律 |
| 鼓組模式 | 分頻頻譜通量偵測大鼓、小鼓、腳踏鈸（實驗性） |
| 節奏 | 自動偵測 BPM 與強拍位置，量化到十六分或八分音符；拍號 4/4、3/4、2/4 |
| 輸出 | 樂譜畫面（abcjs）、播放並標示目前音符、下載 MIDI／ABC／SVG、列印或存成 PDF、可直接修改 ABC 原始碼 |

## YouTube 的限制

瀏覽器無法直接下載 YouTube 音訊（跨網域限制與 YouTube 服務條款），所以本頁使用 `getDisplayMedia` 擷取分頁音訊：選擇「這個分頁」並勾選「分享分頁音訊」，影片播放時同步錄音。需要桌面版 Chrome 或 Edge；Safari、Firefox 與手機瀏覽器不支援擷取分頁音訊，請改用上傳檔案。

## 第三方元件（`vendor/`）

- `basic-pitch.bundle.js`：[@spotify/basic-pitch](https://github.com/spotify/basic-pitch-ts) 1.0.1 與 [TensorFlow.js](https://github.com/tensorflow/tfjs) 3.21，Apache-2.0，用 esbuild 打包成單一檔案。
- `basic-pitch-model.js`：Basic Pitch 模型權重（Apache-2.0），以 base64 內嵌，讓頁面在 `file://` 下也能載入。
- `abcjs-basic-min.js`：[abcjs](https://github.com/paulrosen/abcjs) 6.7.3，MIT。
