# GitHub Projects

👉 [今回の Projects](https://github.com/users/mtkdv/projects/5/views/1)<br>
レイアウトはボード、カラムは`未処理`、`優先事項`、`進行中`、`完了`の４つを使用。<br>
issue を作成したら自動で`未処理`に追加されるよう、ワークフローを設定。<br>
issue と紐付けたコミットが main にマージされたときは、自動で`完了`へ移行。

# GitHub CLI

GitHub CLI を利用することにより、`issue`や`pull request`に関する処理をわざわざブラウザ上で行う必要がなくなり、開発効率が爆上がりしました 💪<br>
以下は開発時に特に使用していた`issue`と`pr`に関するコマンドのエイリアスです。

```shell
i: issue
ic: issue create
ie: issue edit
il: issue list
iv: issue view
p: pr
pc: pr create
pc-develop: pr create --base develop
pc-main: pr create --head staging --base main
pc-staging: pr create --head develop --base staging
pd: pr diff
pe: pr edit
pl: pr list
pm: pr merge --merge
pmd: pr merge --merge --delete-branch
ps: pr checkout
pv: pr view
```

Issue の作成、編集には VSCode を使用。<br>
プルリクの作成時には、マージ元の`head`とマージ先の`base`をあらかじめエイリアスとして固定した以下の３つを使い分けていました。

```shell
pc-develop: pr create --base develop
pc-main: pr create --head staging --base main
pc-staging: pr create --head develop --base staging
```
