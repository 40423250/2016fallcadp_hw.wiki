製作多媒體影音檔案是機械設計工程師在產品設計開發過程中六種表達中的重要技能之一, 因為其中融合口語表達、文字表達、2D 圖像表達與(3D) 動態資料表達、解析模型表達與實體原型表達等內容, 在 2016Fall 的計算機程式與電腦輔助設計實習課程中, 我們將採用 ShareX (建議下載 ShareX portable 版本) 與 Kazam 等兩套用來錄製多媒體影片的工具, 其中 ShareX 以 C# 編寫, 適用於 Windows, 而 Kazam 則採用 Python3 編寫, 可用於 Ubuntu 操作系統環境中的螢幕操作錄影.其中 ShareX 的 Applications settings 主要在設定錄製後的 .mp4 檔案儲存的位置, 而 Task settings 的設定則用來指定影片檔與聲音檔錄製所採用的硬體配置.

而 Kazam 在 Ubuntu 14.04 中的安裝, 可採用:

$ sudo apt-get install kazam

假如其他版本的 Debian 操作系統, 無法使用上述指令安裝者, 可以嘗試利用下列指令安裝:

1
2
3
$ sudo add-apt-repository ppa:kazam-team/stable-series
$ sudo apt-get update
$ sudo apt-get install kazam
安裝 Kazam 後, 在 shell 指令中, 以 kazam& 令其在 background 模式下執行, 並利用 File->Preferences 設定錄音硬體設備.

Kazam 與 ShareX 最大的差別是 Kazam 只能錄製電腦螢幕內的操作 (屬於 Screencast 工具), 而 ShareX 除能錄製螢幕操作外, 還可以錄製 Web Cam 所拍攝的內容 (屬於 Video Recorder 工具).

至於上課所使用的 USB Web Cam 則為 Microsoft Lifecam 系列.

二十一世紀的科技發展, 拜網路普及與數位運算能力大幅提升之賜, 使得集合在不同地理位置與時區上的工程師, 執行同步或非同步協同產品開發專案的模式, 已然成為常態.

因此, 協同產品設計實習系列課程從大一的計算機程式開始, 即導入與網路相關的技術與分散式版次專案管理的概念, 並希望透過隨後的網際內容管理、電腦輔助設計實習與協同產品設計實習等課程之研習, 讓學員充分理解機械設計工程師在團隊間必須仰賴口語表達、文字表達、2D 靜態文件表達、3D 動態文件表達 (含影音多媒體文件表達)、理論分析表達與實體原型表達等六種表達方式進行溝通.

接下來, 我們列出學校已經購買, 且與本系列課程相關之電子書作為參考 (學員可以在電腦輔助設計室中下載 pdf 檔案):

計算機程式相關:

Pro Git

Learn to Program with Python (本書採用 Python 2.7, 上課時必須改為 Python3 格式)
其次, 2016 Fall 的計算機程式課程的倉儲位於: https://github.com/mdecourse/2016fallcp, 我們將要採用兩個網際程式系統與一個可攜單機跨平台程式系統導引 Python3 計算機程式的學習, 網際程式系統分別是 http://8888.kmol.info 與 https://mdecourse.github.io/reeborg2016/reeborg.html, 而單機可攜跨平台系統則將採用 Anaconda 製作.


