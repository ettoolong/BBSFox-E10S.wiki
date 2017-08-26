關於 BBSFox 在 Firefox 57 後不能用的問題，說實話，應該就是沒救了。作為 BBSFox 的開發者，自己寫的套件再也不能用了，這中間的失落感相信是不會比一個使用者少的。

隨著 Firefox 57 的腳步逼近，我覺得我應該出來談談 BBSFox 的問題了。

從 2009 年底開始開發 BBSFox，到最近的一版更新大約經歷了 7 年左右，這中間我從完全不會寫 Firefox 套件，Javascript 也不怎麼熟，到後來開發出許多個自己的套件。時至今日，再回頭去看自己第一版的原始碼，都會覺得汗顏，許多的錯誤和亂七八糟的 code 皆因自己弱弱的 Javascript 能力所致。

但凡事總有個開端，RPG 的角色總有經歷等級1 的時候，一路走來也得到許多人的幫助，從 MozTW 論壇上的網友，到 MozTW 社群的一些朋友，再到巴哈和 PTT 的一些使用者，都給了我許多功能上的建議和技術上的協助，讓我在開發 BBSFox 的過程中不斷學習和進步，在此致上由衷的感謝。

回首過去，一路學習 Firefox 的套件架構，了解 Firefox XUL Overlay 機制，這段時期尤其辛苦，所有對套件開發有用的文件散落在 MDN 的所有角落，每次遇到問題都是花很多時間在找各種文件和可能有用的討論。然後新的 jetpack 架構推出，帶來線上的套件開發工具，
緊接著 Add-on SDK 推出，推出 cfx 和 jpm 這些工具，不但開發套件所需的文件有了更有系統的整理，開發套件的門檻也降低了許多。然後 Firefox 開始推 E10S 架構，又回到了大家到處翻找文件讓套件支援 E10S 的痛苦時期。最後，Firefox 迎來了對 WebExtension 的支援，開發套件更加容易，也走向了 Mozilla 一直致力於開放和標準化的目標。

而此時 Firefox 內部已有 3 套不同的套件架構(XUL/Add-on SDK/WebExtension)，對維護 Firefox 的工程師來說，同時支援 3 組套件架構更是一項巨大的挑戰。Mozilla 將使用者的隱私和安全作為重要的目標，XUL Overlay 強大的改造能力帶來套件和使用者安全性的挑戰，基於安全性問題，取消 XUL Overlay 套件的支援是勢在必行。

雖然最後 BBSFox 也從 XUL Overlay 移植到 Add-on SDK 上，不過這並沒有延續 BBSFox 的壽命，只是讓 BBSFox 在最後的一年仍然保有對 E10S 的良好支援。至於用 WebExtension 改寫 BBSFox 這個問題，雖然有想過，但是因為 WebExtension 目前還缺一些關鍵的 API(主要是 Socket API)，所以沒辦法作，以後如果需要的 API 都支援了，我應該會把 BBSFox 用 WebExtension 改寫吧。

另外有人提到 PTT 已支援 WebSocket 連線，BBSFox 可以用 WebSocket 來連，這樣就可以用目前的 WebExtension API 做到，這答案是肯定的。不過有兩個原因讓我暫時沒有想要這麼作：
1. 已經有人做好了從 PttChrome 移植的版本，PttChrome 本身也是一套很不錯的 BBS Client 套件，功能和 BBSFox 也大同小異，重複的移植工作似乎不需要做兩次。當然，如果你還是很想讓 BBSFox 支援 WebSocket，你可以 Fork BBSFox 的專案，我可以給你一切有關 BBSFox 原始碼方面的協助。
2. 支援了 WebSocket 的 BBSFox 也只能用來上 PTT，要上巴哈或其他的 BBS 看來也沒辦法，當然我知道也許很多人也只有上 PTT，所以這沒關係，不過這個功能砍成這樣的 BBS Client 我目前是提不太起勁來作。

撇開 Firefox 57 對舊版套件支援這個令人傷心的問題，Firefox 仍然是一個優秀的瀏覽器。一部份人用 Chrome 的原因是因為他快，不過如果你試過 Firefox 57 Nightly 版，你就會覺得 Chrome 這個最快的寶座根本坐不住。另外也有一部份用 Chrome 的人是因為他和自家的服務整合得很好。這個才是 Firefox 真正的痛腳，因為服務就是 Google 自家的。總之，我還是會繼續使用 Firefox，畢竟 BBSFox 只是 Firefox 的一個套件，不是全部。感謝數以千計的志工持續的貢獻，造就了 Firefox，帶給使用者更多的選擇，讓網路更加安全和開放，不被少數的公司所控制，也讓整個網路生態更加健全。

最後，感謝這幾年來所有協助 BBSFox 開發的網友，謝謝你們，我從這個專案上學到了很多，希望以後還能再寫些好用的套件來回饋大家。也歡迎對套件開發有興趣的網友來互相交流，一起來寫些套件讓我們喜愛的瀏覽器更加好用吧。