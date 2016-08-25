Welcome to the BBSFox-E10S wiki!

此為火狐套件 BBSFox 的重開機專案：
* 讓 BBSFox 支援 Firefox E10S 特性
* 重構部份源始碼，讓 BBSFox 更易維護，提高效能
* 重整 SSH 協定部份的實作，目前的模組太亂了，在 AMO 套件驗證中有很多警告來自 SSH 的部份
* 以 Add-on SDK 重新改寫

相關資源：
* BBSFox 套件頁面：https://addons.mozilla.org/zh-tw/firefox/addon/bbsfox/
* BBSFox MozTW 討論區頁面：https://forum.moztw.org/viewtopic.php?t=30217

Wiki 索引：
* [如何連線](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost)
  * [建立 Telnet 連線](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost#%E5%BB%BA%E7%AB%8B-telnet-%E9%80%A3%E7%B7%9A)
  * [建立 SSH 加密連線](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost#%E5%BB%BA%E7%AB%8B-ssh-%E5%8A%A0%E5%AF%86%E9%80%A3%E7%B7%9A)
  * [設定自動登入](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost#%E8%A8%AD%E5%AE%9A%E8%87%AA%E5%8B%95%E7%99%BB%E5%85%A5)
  * [斷線問題](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost#%E6%96%B7%E7%B7%9A%E5%95%8F%E9%A1%8C)
  * [關閉連線中的分頁](https://github.com/ettoolong/BBSFox-E10S/wiki/ConnectToHost#%E9%97%9C%E9%96%89%E9%80%A3%E7%B7%9A%E4%B8%AD%E7%9A%84%E5%88%86%E9%A0%81)
* [滑鼠瀏覽](https://github.com/ettoolong/BBSFox-E10S/wiki/MouseBrowsing)
* [備份文章內容](https://github.com/ettoolong/BBSFox-E10S/wiki/DownloadArticle)
  * [備分 PTT 的文章](https://github.com/ettoolong/BBSFox-E10S/wiki/DownloadArticle#%E5%82%99%E5%88%86-ptt-%E7%9A%84%E6%96%87%E7%AB%A0)
  * [備分其他站台的文章](https://github.com/ettoolong/BBSFox-E10S/wiki/DownloadArticle#%E5%82%99%E5%88%86%E5%85%B6%E4%BB%96%E7%AB%99%E5%8F%B0%E7%9A%84%E6%96%87%E7%AB%A0)
  * [使用好讀模式](https://github.com/ettoolong/BBSFox-E10S/wiki/DownloadArticle#%E4%BD%BF%E7%94%A8%E5%A5%BD%E8%AE%80%E6%A8%A1%E5%BC%8F)
* [PTT 站台支援](https://github.com/ettoolong/BBSFox-E10S/wiki/PTT-Function)
  * [偵測文章代碼](https://github.com/ettoolong/BBSFox-E10S/wiki/PTT-Function#%E5%81%B5%E6%B8%AC%E6%96%87%E7%AB%A0%E4%BB%A3%E7%A2%BC)
  * [開啟文章網址](https://github.com/ettoolong/BBSFox-E10S/wiki/PTT-Function#%E9%96%8B%E5%95%9F%E6%96%87%E7%AB%A0%E7%B6%B2%E5%9D%80)
  * [推文工具](https://github.com/ettoolong/BBSFox-E10S/wiki/PTT-Function#%E6%8E%A8%E6%96%87%E5%B7%A5%E5%85%B7)
* [開發版模式](https://github.com/ettoolong/BBSFox-E10S/wiki/DeveloperMode)
* [常見問題](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A)
  * [畫面排版問題](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E5%AD%97%E5%9E%8B%E8%A8%AD%E4%BA%86%E6%B2%92%E7%94%A8%E7%95%AB%E9%9D%A2%E6%8E%92%E7%89%88%E4%BA%82%E6%8E%89)
  * [滑鼠瀏覽問題](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E6%BB%91%E9%BC%A0%E7%80%8F%E8%A6%BD%E5%9C%A8%E6%9F%90%E4%BA%9B%E7%AB%99%E5%8F%B0%E4%B8%8D%E8%83%BD%E7%94%A8)
  * [簡體站台](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E5%8F%AF%E4%BB%A5%E9%80%A3%E7%B0%A1%E9%AB%94%E7%AB%99%E5%8F%B0%E5%97%8Egb2312%E7%B7%A8%E7%A2%BC)
  * [舊版 Firefox 支援](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E4%B8%8D%E8%83%BD%E6%94%AF%E6%8F%B4%E8%88%8A%E7%89%88%E6%9C%AC%E7%9A%84-firefox-%E5%97%8E)
  * [套件衝突](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E5%A5%97%E4%BB%B6%E8%A1%9D%E7%AA%81%E6%80%8E%E9%BA%BC%E8%BE%A6)
  * [測試版](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E8%A6%81%E8%A3%9Damo%E4%B8%8A%E7%9A%84%E6%AD%A3%E5%BC%8F%E7%89%88%E9%82%84%E6%98%AF%E9%80%99%E9%82%8A%E7%9A%84%E6%B8%AC%E8%A9%A6%E7%89%88)
  * [回報問題](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E6%88%91%E5%8F%AF%E4%BB%A5%E5%9C%A8-amo-%E5%AE%98%E7%B6%B2%E5%8F%8D%E6%98%A0%E5%95%8F%E9%A1%8C%E5%97%8E)
  * [改造 BBSFox](https://github.com/ettoolong/BBSFox-E10S/wiki/Q&A#%E6%88%91%E6%83%B3%E6%94%B9%E9%80%A0-bbsfox%E5%A6%82%E4%BD%95%E9%96%8B%E5%A7%8B)
* [版本歷史](https://github.com/ettoolong/BBSFox-E10S/wiki/History)
  * [主要發行版本](https://github.com/ettoolong/BBSFox-E10S/wiki/History#%E4%B8%BB%E8%A6%81%E7%99%BC%E8%A1%8C%E7%89%88%E6%9C%AC)
  * [致謝](https://github.com/ettoolong/BBSFox-E10S/wiki/History#%E8%87%B4%E8%AC%9D)
* [技術文件參考](https://github.com/ettoolong/BBSFox-E10S/wiki/Reference)

徵求想參與開發的伙伴，討論目前套件問題，原始碼修改，功能需求等。