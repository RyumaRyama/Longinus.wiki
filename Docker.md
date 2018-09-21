# Dockerとは
- 軽量な仮想化を実現
- OSイメージを共有して複数の端末で利用可能
  - 共有されているOSイメージを取得してローカル環境で実行

# Dockerの準備
1. Docker for Macのインストール  
   1.  [docker](https://store.docker.com/editions/community/docker-ce-desktop-mac)にアクセス
   2. dmgを取得してインストール
   3. 完了すると起動する
   4. "docker version"をコマンドで実行
## この辺怪しいかも
2. Docker上にrails環境構築
   1. rubyをdockerに導入
      - docker pull ruby:2.5.1
   2. mysqlをdockerに導入
      - docker pull mysql:5.7
# 参考
[docker rails MySQL](https://qiita.com/orangeboy/items/668dea05722706a11874)