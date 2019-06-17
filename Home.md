==網站設計==
## Intro
這是紀念社工前輩的網站，由徐震老師為起始點

## Functions
### 展覽館
* 瀑布流 [Masonry](https://github.com/desandro/masonry)
	* Ex: https://www.glauce.com/ 
* 呈現文檔、照片
	* PDF/文章以標題文字呈現
	* PNG/書法、詩作、照片以圖片呈現，書法、詩作下方有文字說明以方便search
	* 文章、書法、詩作用不同色系的圖磚做底，最好可以做點Random
* 選用tag，以filter來決定要呈現單一或多重訊息

### 大事紀
* 時間軸 [timeline](https://timeline.knightlab.com/)
* 呈現三個軸線，可以勾選，內定有徐震
	* 徐震個人史(不同人)(時間、標題、內容)
	* 社會福利史(時間、標題、內容)
	* 台灣大事記(時間、標題、內容)
* [Timeline Demo] (https://oxy.casehsu.org/timeline/)

### 關係圖
* 社會網絡 [SNA]()
* 呈現徐老師關係類型(朋友、同事、師生)
	* [溯源]做某人與徐老師之關係，或是某兩人間之關係
	* [開枝]做徐老師之學生及其影響
	* 結點node不同關係以不同顏色關係線relation區分
	* 關係線relation不同親等以濃淡表達
	* 上下關係看能否有箭頭或是濃淡來表達(師徒)
* 基本訊息：人、簡介、經歷、著作、參考資料
* [SNA Demo](https://oxy.casehsu.org/sna/)

### 主題探索
* 文字雲 [TagCanvas](http://www.goat1000.com/tagcanvas.php)
* 用結巴將徐老師文章中常見訊息，用TFIDF抓出常出現重點，以文字雲方式呈現

