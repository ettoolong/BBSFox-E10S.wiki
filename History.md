## 版本歷史
BBSFox 專案始於 2009 年 10 月，最初的版本源自 MozTW 上出現過的 FireBBS 專案，當時主要是重寫了顯示用的模組。2009 年 11 月，PCMan 在 MozTW 上推出了 pcmanfx。有鑑於 PCMan 的版本的設計上很多地方比原先的 FireBBS 好，於是就以 pcmanfx 0.1.8 為基礎，拿掉 pcmanfx 當中以 canvas 繪圖模式的顯示模組，改以 BBSFox 0.1.2 當中的純文字顯示模組替換。所以實際上 BBSFox 最初的原始碼大部份都是來自 pcmanfx。之後以此為基礎的 BBSFox 開始加入各種功能，像是圖片預覽、影片視窗、滑鼠瀏覽等功能。早期的 BBSFox 在顯示速度上有很多效能問題(相較之下以 canvas 顯示的 pcmanfx 效能較佳)，經過多次對顯示模組的修改和調整，並逐步引入 CSS3 的許多特性，才讓效能接近繪圖模式的顯示。

## 主要發行版本：
* 2010 年 5 月，在 MozTW 上開始了討論串(BBSFox 1.0.17 版)，收集網友的意見，滑鼠瀏覽和滑鼠手勢的支援就是在這時期加入的，並引入 CSS3 特性處理雙色字顯示以及 UAO 的轉換支援。
* 2010 年 8 月，BBSFox 在 AMO 上通過審核釋出第一個正式版 BBSFox 1.0.65。
* 2011 年 4 月，BBSFox 2 推出，引入部份 CSS3 特性，作出第二版的顯示模組，提供好讀模式，下載文章等功能。
* 2013 年 2 月，BBSFox 3 推出，引入更多 CSS3 特性，作出第三版的顯示模組，支援字體拉伸和自訂行列數，複製 ANSI 色碼，支援 SSH 連線。
* 2015 年 5 月，BBSFox 4 推出，改寫了大量原始碼，將專案移至 GitHub，加入對 Firefox E10S 的支援並持續強化顯示模組，可支援自訂顯示色彩。
* 2016 年 9 月，BBSFox 5 推出，以 Addon SDK 重新改寫為無須重啟的 jetpack 套件，引入 ES6 語法，整理了部份原始碼，移除了內嵌影片的功能。

## 為什麼要使用純文字顯示模組？
BBSFox 堅持使用純文字顯示模組的原因在於使 BBSFox 能和 Firefox 裡的眾多套件互動，當安裝了翻譯套件，就能在 BBS 頁面中使用翻譯功能，當安裝了縮址套件、滑鼠手勢套件，也都能在 BBS 頁面使用自如，讓瀏覽 BBS 頁面有如瀏覽一般網頁，完全與 Firefox 瀏覽器融為一體，提供最自然的瀏覽體驗。

## 特色
* 以 Html5 + CSS3 為基礎的顯示模組
* 支援各別站台自訂設定值
* 支援下載文章和好讀模式
* 支援 SSH 加密連線
* 支援代理伺服器
* 支援圖片預覽
* 支援滑鼠瀏覽和滑鼠手勢
* 支援雙色字和閃爍字
* 支援 UAO 轉換
* 支援自訂行列數
* 支援設定背景圖片
* 支援 ANSI 色碼複製
* 支援黑名單
* 支援來訊通知
* 支援自動登入和防閒置
* 支援標點符號輸入並提供上色碼工具
* 提供各種常用快捷鍵

## 致謝

原始碼內容：
* Hong Jen Yee (pcmanfx 的原作者)
* u881831 (forum.moztw.org) 協助問題修正，同時也是 pcmanfx-0.1.8_r40+_alpha 版本的作者

英文版翻譯：
* pc102880 (forum.moztw.org)
* u881831 (forum.moztw.org)

技術協助、功能建議、測試和問題回報：
* pc102880 (forum.moztw.org)
* 筆筆 (forum.moztw.org)
* homegoyes (forum.moztw.org)
* Velociraptor (forum.moztw.org)
* gejiod (forum.moztw.org)
* orange (forum.moztw.org)
* alex301 (forum.moztw.org)
* JoJos (forum.moztw.org)
* TC_player (forum.moztw.org)
* happyday (forum.moztw.org)
* capcomfan2010 (forum.moztw.org)
* chenlarry124 (forum.moztw.org)
* Kill (forum.moztw.org)
* ryan0805 (forum.moztw.org)
* waytin (forum.moztw.org)
* 54fu0 (forum.moztw.org)
* tonyxfg (forum.moztw.org)
* tanchen (forum.moztw.org)
* jonnysun (forum.moztw.org)
* bot3700 (forum.moztw.org)
* duolin (forum.moztw.org)
* bowei12 (forum.moztw.org)
* holic3x (forum.moztw.org)
* 浩 (forum.moztw.org)
* akuma (forum.moztw.org)
* shyangs (forum.moztw.org)
* dada234234 (forum.moztw.org)
* david7928 (forum.moztw.org)
* spreee (forum.moztw.org)
* Coopoo (forum.moztw.org)
* hyk (forum.moztw.org)
* mmis1000 (forum.moztw.org)
* adam (forum.moztw.org)
* house_chiu (forum.moztw.org)
* kk7system (forum.moztw.org)
* Treant (ptt.cc)
* maplemeowcat (ptt.cc)
* abatw (ptt.cc)
* fljh90047 (ptt.cc)
* MARGHT (ptt.cc)
* mybaby520 (ptt.cc)
* poxazrt (ptt.cc)
* Mysterioux (ptt.cc)
* iamchucky (ptt.cc)
* yukitowu (ptt.cc)
* WFXX (ptt.cc)
* vanjr (ptt.cc)
* mayuyu (ptt.cc)
* orange0319 (ptt.cc)
* doom3 (ptt.cc)
* exam1 (bbs.gamer.com.tw)
* zendic (bbs.gamer.com.tw)
* a11221 (bbs.gamer.com.tw)
* tottoko (bbs.gamer.com.tw)
* icearea (bbs.gamer.com.tw)
* legnaleurc (github.com)
* polar2031 (github.com)
* ngoo5tsong5sik (github.com)
* snyoung (github.com)
* r901042004 (github.com)