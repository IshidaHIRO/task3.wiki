### Gemfileの変更　
　変更前
　　gem 'sqlite3'
　変更後
　　gem 'sqlite3', group: :development
　　# 本番ではpostgressを使用する
　　gem 'pg', group: :production

### gemのインストール　
　$ bundle install

### データベースの設定
config/database.yml の中身を変更する
production:
 <<: *default
 adapter: postgresql
 encoding: unicode
 pool: 5
このときymlファイルのインデントは半角スペース2つで行い、全角空白でインデントしないように注意

### Herokuでアプリ作成
$ heroku create

### Herokuにアプリをデプロイする
(master)$ git push heroku master

#Herokuでマイグレーションする #  
$ heroku run rake db:migrate
 