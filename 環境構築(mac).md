# 準備するもの
##1. Xcode
App Storeからインストール

##2. Homebrew
以下のサイトの中央にあるスクリプトを実行  
[http://brew.sh/index_ja.html](http://brew.sh/index_ja.html)

Wiki編集時はこんな感じでした  
`$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

##3. rbenv
`$ brew install rbenv`

##4. ruby-build
`$ brew install ruby-build`

##5. Ruby 2.0.0-p481
`$ rbenv install 2.0.0-p481`

##6. bundler
`$ gem install bundler`

##7. rails 4.2.3
`$ gem install rails -v 4.2.3`

##8. Railsプロジェクトを設置するフォルダを作成
個人的にはこんな感じが好みです  
`$ cd ~`  
`$ mkdir Works`  
`$ cd Works`  
`$ mkdir school`  

##引用
[【rbenv+bundler】初心者向けRuby on Rails環境構築ガイド(mac)](http://qiita.com/KohtaMiyairi/items/17377feedc7bf9b8c5e8)