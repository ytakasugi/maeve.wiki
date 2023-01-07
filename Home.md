# 機能追加の仕方

1. `maeve-kernel/src/model`配下に機能別(テーブル別)のファイルを追加
2. `maeve-kernel/src/repository`配下に機能別(テーブル別)のファイルを追加したうえで、トレイトを記述する
3. `maeve-adapter/src/model`配下に機能別(テーブル別)のファイルを追加
4. `maeve-adapter/src/repository`配下に機能別(テーブル別)のファイルを追加したうえで、データベース処理を記述
    - この段階で必要なSQLを`maeve-adapter/sql/`配下に追加しておく
5. `maeve-app/src/model`配下に機能別(テーブル別)のファイルを追加
6. `maeve-app/src/usecase`配下に機能別(テーブル別)のファイルを追加
7. `maeve-driver/src/model`配下に機能別(テーブル別)のファイルを追加
8. `maeve-driver/src/module/mod.rs`に新規作成したRepositoryを反映
9. `maeve-driver/src/routes`配下に機能別(テーブル別)のファイルを追加
10. `maeve-driver/src/startup/mod.rs`にルーティングを追加