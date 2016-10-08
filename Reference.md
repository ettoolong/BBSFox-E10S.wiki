# 技術文件參考

## 技術文件
Add-on SDK | [原始碼(GitHub)](https://github.com/mozilla/gecko-dev/tree/master/addon-sdk/source)
* [Add-on SDK](https://developer.mozilla.org/en-US/Add-ons/SDK)
* [jpm](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm) | [Signing Firefox add-ons with jpm sign](https://blog.mozilla.org/addons/2015/12/18/signing-firefox-add-ons-with-jpm-sign/) | [Using third-party modules (jpm)](https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/Using_third-party_modules_(jpm))
* [package.json](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/package_json)
* [Module structure of the SDK](https://developer.mozilla.org/zh-TW/Add-ons/SDK/Guides/Module_structure_of_the_SDK) | [loader](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/_loader)
* [preferences/service](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/preferences_service) | [simple-prefs](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/simple-prefs)
* [Localization](https://developer.mozilla.org/en-US/Add-ons/SDK/Tutorials/l10n)
* [Content Scripts](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/Content_Scripts)
* [context-menu](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/context-menu)
* [tabs](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/tabs) | [tabs/utils](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/tabs_utils)
* [windows](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/windows) | [window/utils](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/window_utils)
* [self](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/self)
* [chrome](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/chrome)
* [system](https://developer.mozilla.org/en-US/Add-ons/SDK/High-Level_APIs/system)
* [ui/button/toggle](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/ui_button_toggle) | [ui/button/action](https://developer.mozilla.org/en-US/Add-ons/SDK/Low-Level_APIs/ui_button_action)

MDN 文件
* [Custom about: URLs](https://developer.mozilla.org/en-US/docs/Custom_about:_URLs)
* [Add-on Debugger](https://developer.mozilla.org/en-US/Add-ons/Add-on_Debugger)
* [Tabbed browser](https://developer.mozilla.org/en-US/Add-ons/Code_snippets/Tabbed_browser)
* [nsIIOService](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIIOService)
* [nsISocketTransportService](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsISocketTransportService)
* [nsIProtocolProxyService](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIProtocolProxyService)
* [nsIScriptableUnicodeConverter](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIScriptableUnicodeConverter)

E10S 相關
* [Working with multiprocess Firefox](https://developer.mozilla.org/en-US/Add-ons/Working_with_multiprocess_Firefox)
* [Message manager overview](https://developer.mozilla.org/en-US/Firefox/Multiprocess_Firefox/Message_Manager/Message_manager_overview)
* [Message manager](https://developer.mozilla.org/en-US/Firefox/Multiprocess_Firefox/Message_Manager)
* [nsIFrameScriptLoader](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIFrameScriptLoader)
* [nsIMessageListenerManager](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIMessageListenerManager)
* [nsISyncMessageSender](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsISyncMessageSender)
* [Frame script loading and lifetime](https://developer.mozilla.org/en-US/Firefox/Multiprocess_Firefox/Frame_script_loading_and_lifetime)
* [Cross Process Object Wrappers](https://developer.mozilla.org/en-US/Firefox/Multiprocess_Firefox/Cross_Process_Object_Wrappers)

XPCOM 相關
* [How to build an XPCOM component in JavaScript](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Guide/Building_components_in_JavaScript)
* [nsIComponentRegistrar](https://developer.mozilla.org/en-US/docs/Mozilla/Tech/XPCOM/Reference/Interface/nsIComponentRegistrar#autoUnregister())

其他參考
* [Coding style guide](https://github.com/mozilla/addon-sdk/wiki/Coding-style-guide)
* [Converting an old overlay-based Firefox extension into a restartless addon](https://flagfox.wordpress.com/2014/01/19/writing-restartless-addons/)
* [XUL Migration Guide](https://developer.mozilla.org/en-US/Add-ons/SDK/Guides/XUL_Migration_Guide)
* [Community developed modules](https://github.com/mozilla/addon-sdk/wiki/Community-developed-modules)
* [UAO](https://moztw.org/docs/big5/)

## 套件參考
Telnet 連線套件
* PCMan BBS 擴充套件(另稱pcmanfx) | [原始碼(GitHub)](https://github.com/pcman-bbs/pcman-firefox) | [AMO](https://addons.mozilla.org/zh-tw/firefox/addon/pcman-bbs-extension/)
* pcmanfx 修改版 | [討論區(MozTW)](https://forum.moztw.org/viewtopic.php?t=30748)
* pcmanfx-unofficial | [討論區(MozTW)](https://forum.moztw.org/viewtopic.php?t=31697)
* FireBBS | [原始碼(GitHub)](https://github.com/l-hedgehog/firebbs.l-hedgehog) | [AMO](https://addons.mozilla.org/zh-tw/firefox/addon/firebbsl-hedgehog/)

SSH 連線套件
* FireSSH | [網站](http://firessh.net/) | [原始碼(GitHub)](https://github.com/mimecuvalo/firessh) | [paramikojs(GitHub)](https://github.com/mimecuvalo/paramikojs) | [AMO](https://addons.mozilla.org/zh-tw/firefox/addon/firessh/)

滑鼠手勢套件
* FireGestures | [網站](http://www.xuldev.org/firegestures/) | [原始碼(GitHub)](https://github.com/gomita/firegestures/) | [AMO](https://addons.mozilla.org/zh-tw/firefox/addon/firegestures/)

其他套件
* PttChrome | [原始碼(GitHub)](https://github.com/iamchucky/PttChrome) | [ChromeStore](https://chrome.google.com/webstore/detail/pttchrome/hhnlfapopmaimdlldbknjdgekpgffmbo) | [粉絲團](https://www.facebook.com/pttchrome)
