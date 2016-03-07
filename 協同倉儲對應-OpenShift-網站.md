https://github.com/2015fallhw/2016springcd.git 倉儲資料採用 wsgi (一種網際程式運行方式) 與 Flask (一種Python 網際程式框架),可以利用 git remote add 與 OpenShift 的網站同步: http://cd-2015fallhw.rhcloud.com/

而 git remote add 與 git remote -v 的有效設定存在近端的 .git 目錄中.

wsgi 與 Flask 網際程式架構, 可以讓各機械設計工程師, 以協同的方式來建立網際輔助機械設計應用流程, 在本協同產品設計實習課程中, 則利用 2D 與 3D 零組件繪圖的模式, 讓使用者熟悉 Github Collaborator 協同與 Pull Request 協同流程的差異, 並且從中配合產品設計的需求, 安排適合的協同設計流程.

註: 特別注意 OpenShift 端只能與 master 分支同步, 若使用其他分支 (例如, gh-pages 分支) 則 OpenShift 雲端對應程式將無法啟動.