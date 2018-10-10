# Herokuへのデプロイ手順
1. Dockerfileがあるディレクトリへ移動する
2. ```heroku login```でログイン
3. ```heroku container:login```でコンテナを扱える状態にする
4. ```heroku container:push web -a hobbycom```を実行しpushする
5. ```heroku container:release web -a hobbycom```でreleaseする
6. ```heroku open -a hobbycom```でアプリのURLに自動でアクセスしてくれるので，動作を確認する

## loginについて
基本的に一度ログインすると状態が残るので，PCの電源を落とすなどしなければ必要ないと思われる