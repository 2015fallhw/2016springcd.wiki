當 gh-pages 分支資料更新並提交推送後, 希望將內容合併到 master:

先在本地端從 gh-pages 分支切換到 master 分支.

git checkout master

指定將 gh-pages 分支的版本內容合併到目前所在的 master 分支.

git merge gh-pages

假如合併後, 不再需要 gh-pages 分支的資料, 則刪除 gh-pages 分支內容.

git branch -d gh-pages

從本地端將合併進 master 的資料, 推送到遠端.

git push