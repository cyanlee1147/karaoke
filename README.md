# 自己唱 K 歌錄音室

瀏覽器裡的 K 歌錄音 App：選歌、看字幕唱，按「結束並存檔」就會存成人聲加配樂的 MP3，和有字幕的 MP4。

網頁：https://cyanlee1147.github.io/karaoke/

## 功能

- 中文、英文、日文、法文歌曲，和三種沒有歌詞的自由唱配樂
- 逐字變色字幕、羅馬拼音、中文翻譯，會一起錄進影片
- 升降 Key、速度、導唱旋律、回音、人聲對拍
- 加入自己的伴奏檔和 LRC 歌詞，語言名稱可以自訂
- 橫式和直式影片，手機可安裝到主畫面

錄音只留在使用者自己的裝置，不會上傳。

## 加一首歌

在 `index.html` 的 `SONGS` 加一筆資料，寫法在程式註解裡。`lang` 填新的語言名稱，歌本就會自動多一個分頁。

## 需求

MP4 需要支援 WebCodecs 的瀏覽器（新版 Chrome、Edge、Safari）；不支援時會改存 MP3。麥克風需要 https 網址。

在自己的電腦上預覽：`python3 -m http.server`，再開 http://localhost:8000 。

## 歌曲與套件

內建歌曲是 1928 年以前的老歌與民謠，另有兩首唐詩搭配原創旋律。編碼使用 [lamejs](https://www.npmjs.com/package/@breezystack/lamejs)（LGPL）與 [mp4-muxer](https://www.npmjs.com/package/mp4-muxer)（MIT），授權全文在 `lib/`。
