# 常見問題

## 字型設了沒用？畫面排版亂掉？
* 火狐沒有勾選優先使用網頁指定字型
* 火狐等寬字型指定有問題
* 新同文堂繁體處指定了轉換字型(在新同文堂設定頁處請把MingLiU放最前面或是將 **BBSFox選項>設定>雜項>避免新同文堂對BBS頁面作自動轉換** 勾選)

## 指示輸入位置的游標錯位？
* 可能是調整到頁面縮放的顯示比例了(即BBS頁面不是以100%的比例顯示)，用Ctrl+0(數字零)這個熱鍵把BBS頁面的顯示比例調回100%即可。
* 可能需檢查是否有裝了會控制畫面顯示比例的套件，如果有，要設定該套件在BBS的頁面顯示比例是100%。如果沒有，可能只是一時操作到FX內建的調整顯示比例的功能而已，用Ctrl+0這個熱鍵調回來就可以了(Mac版的使用者則是Command+0這個熱鍵)。

## 畫面最右邊有些字被切掉了？
* 同上一個問題，用Ctrl+0(數字零)這個熱鍵把BBS頁面的顯示比例調回100%即可。這兩個問題往往是一起發生的。
* 如果已經確認頁面的顯示比例為100%但仍有切字問題，可能是其他問題造成：
  * 目前已知在 Windows 下使用 MacType 可能會造成此問題。
  * 於 Firefox 網址列輸入 **about:config** 搜尋 **extensions.bbsfox2.DynamicRenderTest** 改成 **true**。

## 使用思源黑體或其他等寬字體，但卻遇到行高問題，背景色蓋到別行
* 啟用[開發版模式](https://github.com/ettoolong/BBSFox-E10S/wiki/DeveloperMode)，然後在 **BBSFox選項>設定>顯示>字元顯示>修正ANSI圖** 勾選它。

## 不能拉寬字體填滿寬螢幕？
* 可在 **BBSFox選項>設定>顯示>畫面顯示字體大小調整方式>維持字體長寬比** 取消勾選。
* **注意！取消這個勾選在部份電腦上有可能造成畫面抖動問題**。

## 點了BBS中的鏈結可以不要跳到新分頁嗎？
首先，**FireFox>選項>分頁>用新分頁開啟鏈結後自動切換至該分頁** 取消勾選。
之後有5種方法可以選擇(擇一即可)：
* 裝[TMP](https://addons.mozilla.org/zh-tw/firefox/addon/tab-mix-plus/)，**TMP設定>分頁>開啟分頁>彈出視窗** 取消勾選。這個算是建議的作法之一，但是也可能有人不想多裝這個套件。
* Firefox 網址列輸入 **about:config** 搜尋 **browser.tabs.loadDivertedInBackground** 改成 **true**。此方法比較**不建議**，會連帶影響 Firefox 視窗的一些行為，像是其他軟體要以 Firefox 開啟一個網址時，Firefox 不會自動被帶到前景。
* 啟用[開發版模式](https://github.com/ettoolong/BBSFox-E10S/wiki/DeveloperMode)，然後在 **BBSFox選項>設定>滑鼠>BBS畫面點擊鏈結後不要自動跳到新的分頁** 勾選它。(不建議)
* 習慣以滑鼠中鍵替代左鍵點選(無中鍵的環境除外，例如：筆電觸控板)。作者最建議的是這一個，因為這是標準 Firefox 在一般網頁的操作方式，滑鼠中鍵點選鏈結就會自動以背景開啟鏈結，BBSFox 的設計概念是讓 BBS 上的所有操作都和一般網頁一致。所以會建議使用者習慣Firefox 原有的操作和設計，或用其他套件來自訂。
* 搭配 [FireGestures](https://addons.mozilla.org/zh-tw/firefox/addon/firegestures/) 套件，設定[用新分頁開啟鏈結(背景分頁)]這個手勢，要一次開很多連結時候可以用：**進階設定>按鍵手勢>按住ctrl鍵並劃過鏈結>於分頁中開啟所有劃過的連結**。

## 滑鼠瀏覽在某些站台不能用？
* 這個功能是透過分析畫面特徵來達成的，無法保證100%支援所有站台。

## 可以連簡體站台嗎(gb2312編碼)？
* **BBSFox選項>設定>顯示>字元顯示>編碼** 自行輸入gb2312，但是因為沒測試，不敢保證沒問題。

## 不能支援舊版本的 Firefox 嗎？
* Firefox 16開始取消一些舊的 CSS3 prefix，以符合標準，加上 BBSFox 2.2.59 在 AMO 套件驗證下有很多相容舊版產生的驗證警告，為了往後對新版 Firefox 的相容性更好，自 BBSFox 3 版開始放棄對太老舊的 Firefox 版本的支援。
  * BBSFox 3 僅支援 Firefox 16 以上版本。
  * BBSFox 4 僅支援 Firefox 38 以上版本。
  * BBSFox 5 僅支援 Firefox 45 以上版本。

## 套件衝突怎麼辦？
* 提供您的套件清單，不過最好您能夠先試一下是和哪個套件衝，能修正的會儘量修。

## 要裝AMO上的正式版還是這邊的測試版？
* 想協助作者測試新功能、新修改的請裝測試版，可以改善此套件的品質。沒人測試可能會造成某些問題未被發現而流入正式版本。反映問題前也請先看看是否已在最新的測試版中被修正。

## 安裝測試版時因套件未簽章而無法安裝
* 若是使用 [Developer Edition](https://www.mozilla.org/firefox/developer/) / [Beta](https://www.mozilla.org/firefox/channel/#beta) / [Nightly](https://nightly.mozilla.org/) 版 Firefox：
  * 於網址列輸入 **about:config** 搜尋 **xpinstall.signatures.required** 改成 **false**，即可安裝未簽章套件。
* 若是使用 [Stable](https://www.mozilla.org/firefox/channel/#firefox) 版 Firefox：
  * 方法一：
    * 於網址列輸入 **about:debugging** 選擇 **載入暫用附加元件**，然後開啟下載的 xpi 檔即可安裝。
    * 此方法也適用於 [Developer Edition](https://www.mozilla.org/firefox/developer/) / [Beta](https://www.mozilla.org/firefox/channel/#beta) / [Nightly](https://nightly.mozilla.org/) 版 Firefox。
    * 以此方法安裝的套件會在關閉 Firefox 後自動移除。
  * 方法二：
    * 在 Firefox 的安裝路徑的 defaults/pref 資料夾新增一個 config-prefs.js 檔案，內容如下：
    ```javascript
pref("general.config.obscure_value", 0);
pref("general.config.filename", "config.js");
    ```

      * 在 Firefox 安裝路徑下新增一個 config.js 檔案，內容如下：
      ```javascript
//
try {
  Components.utils.import("resource://gre/modules/addons/XPIProvider.jsm", {})
    .eval("SIGNED_TYPES.clear()");
} catch(ex) {}
      ```
      * 設定完成後即可安裝未簽章套件。

## 我可以在 [AMO](https://addons.mozilla.org/zh-tw/firefox/addon/bbsfox/) 官網反映問題嗎？
* 建議不要，那邊不是討論區，因此作者沒辦法反覆回文或聯絡您來確認問題，對修正問題沒半點幫助，但是在那邊提出您對套件的建議是可以的。
* 套件問題可在 [MozTW 的 BBSFox討論串](https://forum.moztw.org/viewtopic.php?t=30217) 中反映或是統一在 [這邊](https://github.com/ettoolong/BBSFox-E10S/issues) 回報，或是直接寫信給作者。

## 我想改造 BBSFox，如何開始？
* 聯絡作者，將會提供您所有原始碼細節的協助。