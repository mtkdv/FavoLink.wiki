# Function Region

サーバーレスファンクションのデプロイ先を、デフォルトの`Washington, D.C., USA (East)`から、PlanetScale のデプロイ先と物理的に近い`Tokyo, Japan (Northeast)`に変更しました。<br>
これによりレイテンシーの影響が大きく軽減されました。

# Ignored Build Step

[How to Use the "Ignored Build Step" Field on Vercel](https://vercel.com/guides/how-do-i-use-the-ignored-build-step-field-on-vercel#with-environment-variables)<br>
自動デプロイの対象ブランチを制御するための設定です。<br>
プロジェクトルートに `ignore-build-step.sh` を作成し、Ignore Build Step の Command 欄に `bash ignore-build-step.sh` と入力します。<br>

👉 [ignore-build-step.sh](https://github.com/mtkdv/FavoLink/blob/main/ignore-build-step.sh)

```sh
#!/bin/bash

echo "VERCEL_GIT_COMMIT_REF: $VERCEL_GIT_COMMIT_REF"

if [[ "$VERCEL_GIT_COMMIT_REF" == "staging" || "$VERCEL_GIT_COMMIT_REF" == "main"  ]] ; then
  # Proceed with the build
    echo "✅ - Build can proceed"
  exit 1;

else
  # Don't build
  echo "🛑 - Build cancelled"
  exit 0;
fi
```

今回はブランチを `main`, `staging`, `develop` に分けています。<br>
`main`と`staging`は、それぞれ Vercel の本番環境とプレビュー環境に紐づけています。<br>
`develop`から`staging`、`staging`から`main`に対してプルリクをし、マージされたら Vercel のそれぞれの環境に自動でデプロイされるように設定しました。
