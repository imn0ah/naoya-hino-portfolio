# Portfolio

## 自己紹介（About Me）

国際教養学部を卒業後、物流業界（海運事業）、人材紹介業界（キャリアアドバイザー）での勤務を経験。オーストラリアでのワーキングホリデーを経て、2026年3月からオンラインプログラミングスクール「RUNTEQ」でWeb開発を学習しています。

Ruby on Railsを中心とした個人開発に取り組み、アプリケーションの設計、Dockerによる環境構築、実装、テスト、デプロイまでの一連の開発工程を経験しています。

現在はWebエンジニアへの転職を目指し、就職活動を行っています。

## 技術スキル（Skills）

以下の技術を中心に、個人開発およびプログラミング学習を通じて学習しています。

| 分類 | 技術 |
| --- | --- |
| プログラミング言語 | Ruby, JavaScript, TypeScript |
| フレームワーク・ライブラリ | Ruby on Rails, React |
| マークアップ・スタイル | HTML, CSS |
| データベース | PostgreSQL, MySQL |
| 開発環境 | Docker, Docker Compose |
| バージョン管理 | Git, GitHub |
| テスト | RSpec, Capybara, FactoryBot |
| CI | GitHub Actions |
| コード品質・セキュリティ | RuboCop, Brakeman |

## 制作物（Works）

### お笑い相談所

#### サービス概要
「お笑い相談所」は、新しい「面白い」と出会うきっかけを提供するWebアプリケーションです。

ユーザーが選択した条件に応じたAIによる芸人推薦と、他のユーザーによるおすすめ投稿を通じて、これまで知らなかった芸人や、ネタを見たことがない芸人を発見できます。

#### 使用技術
言語：Ruby 3.4系
フレームワーク：Ruby on Rails 8.1.4.1
フロントエンド：HTML / CSS / JavaScript / ERB / Hotwire（Turbo・Stimulus）/ Bootstrap
JavaScript管理：importmap
ユーザー認証：Devise / devise-i18n
外部API：OpenAI API（gpt-4.1-mini）/ YouTube Data API v3
Docker / Docker Compose
テスト：RSpec / FactoryBot / Capybara / Selenium / SimpleCov
コード品質管理：RuboCop / Brakeman / Bundler Audit / Bullet / Rack::Attack
CI：GitHub Actions
バージョン管理：Git / GitHub
DB：PostgreSQL
デプロイ先：Render

#### 技術的に工夫した点
1.外部APIを組み合わせた機能の実装
OpenAI APIを利用してユーザーの条件に合った芸人を推薦し、YouTube Data APIから関連動画を取得する機能に取り組みます。

外部APIから取得した情報をそのまま信用するのではなく、レスポンスの検証やエラー処理を行い、想定外のデータが返ってきた場合にも適切に対応できる実装を目指します。

2.データベース設計と認可処理
ユーザー、芸人、おすすめ投稿の関連を整理し、複数ユーザーが同じ芸人をおすすめできる仕組みを実装しました。

また、同じユーザーによる同一芸人への重複投稿を防ぎ、投稿者本人のみが編集できるようにすることで、データの整合性とセキュリティを意識した設計にしました。


#### サービスURL・GitHub
サービスURL:https://comedian-recommendations-app.onrender.com

GitHub:https://github.com/imn0ah/comedian_recommendations_app