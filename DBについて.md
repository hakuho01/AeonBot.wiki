## 利用DB
HerokuのPostgresを利用しています。
接続情報は環境変数に置いているのでローカルで試したい人は白鳳まで。

## 接続方法
### gem
`Gemfile`に
~~~
gem 'pg'
gem 'sequel'
~~~
を記述して`bundle install`

### rbファイル
~~~
require 'pg'
require 'sequel'
~~~
でgemを呼び出してから
~~~
Dotenv.load
DB_HOST = ENV['DB_HOST']
DB_USER = ENV['DB_USER']
DB_PASS = ENV['DB_PASS']
DB_NAME = ENV['DB_NAME']
~~~
で環境変数読み込み。
~~~
datasets = Sequel.postgres(DB_NAME, user: DB_USER, password: DB_PASS, host: DB_HOST) # DB接続
puts datasets['SELECT * FROM aeonbot_dev.planes'].to_a # スキーマとテーブルを指定して接続し配列で返す
~~~
この例だと`aeonbot_dev`スキーマの`planes`テーブルのすべてを配列として出力します。