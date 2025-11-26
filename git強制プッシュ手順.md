## 手順

```
# main の最新を取得
git fetch origin

# main に切り替え
git checkout main
git pull origin main

# 作業ブランチに切り替え
git checkout {作業ブランチ名}

# main に対してリベース
git rebase main
```

リベース完了後、履歴を上書きして 強制push
```
git push --force-with-lease origin {作業ブランチ名}
```