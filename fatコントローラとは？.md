## tl;dr

https://github.com/bexus/make-me/wiki/%E9%96%8B%E7%99%BA%E3%81%AE%E4%BB%95%E6%96%B9%5B%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E7%B7%A8%5D%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6で `fatコントローラ`ってめっちゃいうけどなんやねん、、、
って思った？笑

まぁ、ざっくりいうと、

Railsってcontrollerにもともと、
```
1. index
2. new
3. show
4. edit
5. create
6. update
7. destroy
```
がもともと備わってるやん？

あとは、大体`before_action`とか
```
private
def document_params
  ...(省略)
end

def set_params
  ...(省略)
end
```
を書くやん？

んで、
コントローラって基本これだけを最低限にして使いたいねん！

だから、この前の`groups`と`member`の話でいうと、

`groups_controller`で`member`テーブルのレコードを作るのは、あまり理想的じゃないのさ！

まぁ、`groups`と`member`だけのアソシエーションだけなら、ちょっと処理を足すだけでいいけど、

もっと複雑にアソシエーション組んだら、`groups`コントローラのコードがめっちゃ膨れちゃうじゃん？

これを *fatコントローラ* っていうのね！

だから、基本的にディレクトリとか、ファイルは分散させて、一つの一つのファイルの役割を単純化させるべきなのね！


この前の`groups`の`create`アクションとかで`member`とかを作る時は、`usecases`を使って欲しいなって感じ？

`app/usecases/documents/create_usecase.rb`

`app/usecases/documents/update_usecase.rb`

みたいな感じでusecaseについては、コントローラの一つのアクションに関して、一つのファイルを作るって感じ？

これで`app/usecases/documents/create_usecase.rb`は`documents`のコントローラの`create`アクションの動作を移譲されてるんだな！ってわかるじゃん？

こんな感じで、`fatコントローラ`を避けて、ファイルとかディレクトリを分割しよう！！！ってことですね！


`usecases`の書き方とかは、https://github.com/RailsCorp/xtremeを参考にして見て！



