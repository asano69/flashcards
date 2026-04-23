C: git resetのみ実行した場合、ファイルの変更は[残る]

C: git resetのみ実行した場合、`git reset --[mixed] [HEAD]`

Q: コミットを打ち消す新しいコミットを作成するコマンド
A: `git revert <commit-hash>`

Q: リモートの接続先を変更するコマンド
A: `git remote set-url <remote-name> <new-URL>`

Q: リモートの接続先を新たに追加するコマンド
A: `git remote add <remote-name> <new-URL>`

Q: 既存のリモート origin に対して、別の URL を追加するコマンド
A: `git remote set-url --add origin <URL>`

Q: リモートの接続先を削除するコマンド
A: `git remote remove <remote-name>`

C: `git push` は現在のブランチの [upstream] にpush される。

C: `git push -u origin main` は、push と同時に [upstream] を設定する。

C: upstream は [ブランチ] ごとに設定される。


C: 新しく `git switch -c feature` した場合、upstream は [設定されていない]

Q: upstream を設定する典型的なコマンド:
A: `git push -u origin main`

C: `git pull` は現在ブランチの [upstream] から取得する。

Q: ローカルブランチを削除するコマンド
A: `git branch -d <branch-name>`

Q: 新しいブランチを現在のブランチから分岐して作成し、切り替えるコマンド
A: `git switch -c <branch-name>`

Q: 新しいブランチを特定のコミットから分岐して作成し、切り替えるコマンド
A: `git switch -c <branch-name> <commit-hash>`

Q: リモートのブランチを本当に削除するコマンド
A: `git push origin --delete <branch-name>`

Q: リモートに存在しないリモート追跡ブランチを削除する
A: `git fetch --prune`

Q: 既存のブランチに切り替えるコマンド
A: `git switch <branch-name>`

Q: 現在のブランチの名前をもし既存のものが存在すれば上書きして、 `<branch-name>` に変更するコマンド
A: `git branch -M <branch-name>`

Q: git pull origin main を２つのコマンドに分けると
A:
```sh
git fetch origin main
git merge origin/main
```

Q: `git rebase`は、共有ブランチか作業ブランチのどちらで使うべきか
A: 作業ブランチで使うべき。mainの最新コミットにベースを置き換える

Q: リモートブランチの一覧を見るコマンド
A: `git remote -v`

Q: ローカルブランチと追跡先unstream branchを見るコマンド
A: `git branch -vv`
