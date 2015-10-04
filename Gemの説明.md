## [Gem名(Githubリンク)](#)  
Gemの説明をひとこと  
[そのGemが紹介されてるページ](#)  

## [dotenv-rails](https://github.com/bkeepers/dotenv)
環境変数を `/.env` にまとめることができる(DBの設定とか外に漏れたらダメなやつとか)  
.env自体はGithubにpushしないようにして `/.env.sample` をpushするようにする  
.env.sampleには環境変数名はそのままで値だけサンプルデータが入っている  
(個人ごとでDBの設定違うし、そもそも.envがpushされたら外に情報が漏れるからね)  

[環境によって変わる設定値はdotenvを使うと便利](http://qiita.com/closer/items/f8d8ba00ae86d7051764)

## [RSpec](https://github.com/rspec/rspec-rails)
テストコードを英語っぽく書けるかなり有名なGem  
デファクトスタンダードらしいのでこれにしましょう　　

[RailsテストフレームワークRSpecのインストールと基本的な使い方、基礎文法](http://www.atmarkit.co.jp/ait/articles/1409/30/news037.html)

## [pry](https://github.com/pry/pry)
`rails console` が数段便利になる  
コマンドは後々学びましょう  

[Railsの開発効率をあげる - Pryを使ってRailsのコンソールをパワーアップ & デバッグをする](http://ruby-rails.hatenadiary.com/entry/20141024/1414081224)
  
## [hirb](https://github.com/cldwalker/hirb)
`rails console` で `Model名.All` などのオブジェクトを表示させるときに整形して出力してくれる

[hirb を導入して rails console を快適に利用する](http://blog.dakatsuka.jp/2011/05/14/hirb-rails-console.html)

## [Better Errors](https://github.com/charliesome/better_errors)
ページを開いてるときのエラーが標準よりもリッチに表示してくれる

[Railsのデバックが捗るエラー画面 Better Errors 使ってみた！](http://morizyun.github.io/blog/better-error-gem-rails-ruby-rack/)