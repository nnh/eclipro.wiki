## 基礎資料
pandoc<br>
[https://pandoc.org/](https://pandoc.org/)

pandoc-ruby<br>
[https://github.com/alphabetum/pandoc-ruby](https://github.com/alphabetum/pandoc-ruby)

pandocユーザーガイド（日本語）<br>
[http://sky-y.github.io/site-pandoc-jp/users-guide/](http://sky-y.github.io/site-pandoc-jp/users-guide/)

## その他の情報
- [Word templateで指示できる内容](https://qiita.com/sky_y/items/5fd5c9568ea550b1d7af#odtdocx%E3%81%AE%E5%8F%82%E7%85%A7%E7%94%A8%E3%82%B9%E3%82%BF%E3%82%A4%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)
- [pandocの立ち位置(40頁)](https://www.slideshare.net/k16shikano/2015-55455604)
- [pandocの内部処理→html](https://qiita.com/sky_y/items/80bcd0f353ef5b8980ee#%E7%8B%AC%E8%87%AA%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AB%E3%82%88%E3%82%8A%E5%87%A6%E7%90%86%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E6%96%87%E6%9B%B8%E3%81%AE%E4%BB%95%E6%A7%98%E3%82%92%E3%82%AB%E3%83%90%E3%83%BC%E3%81%A7%E3%81%8D%E3%81%A6%E3%81%84%E3%81%AA%E3%81%84%E5%A0%B4%E5%90%88%E3%81%8C%E3%81%82%E3%82%8B)

## 考察
- Web Applicationに組み込めるStyled-textのjavascriptモジュールはhtmlが最も豊富
- Markdownのjavascriptモジュールは原則としてtext入力を前提にされている
- non-editableの指定を可能にするにはmarkdown,asciidocでは不可能

## 現時点での決定事項
- htmlによるrich text入力とする
- word templateを使うことにより、体裁を可能な限り整えてみる

## 必要だが実現出来ないこと
- Wordの目次機能を使った目次の作成、即ちページ番号入りの目次が作成出来ない
- 参考文献の自動フォーマットが出来ない
- 表のセルマージ、幅調整が出来ない