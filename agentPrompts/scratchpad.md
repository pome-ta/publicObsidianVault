class の継承の書き方。


`init〜` の場合。


例えば、`UITableViewController` とすると
```py
class TableViewController(UITableViewController):

  @objc_method
  def initWithStyle_(self, style: NSInteger) -> ObjCInstance:
    self = send_super(
      __class__,
      self,
      'initWithStyle:',
      style,
      restype=ObjCInstance,
      argtypes=[
        NSInteger,
      ],
    )

    return self


```

って、`self` は、そのまま受けて良いんだっけ？`self = ObjCInstance(send_super({{処理}}))` と、`ObjCInstance` 化必要だっけ？

`ObjCInstance` 化必要なのって`NSObject` を継承するときだけだっけ？
何処かに記載。もしくはテストコードで、そんな事例ない？




アノテーションについて。
`NSObject` を継承したclass で、なおかつ`@objc_method` を使ったメソッドと`objc_property` でインスタンス引数の提示をしたいと考えいる。


そこで、`str` (もしくは、`NSString` ?)の扱いについて、相談したい。


```py
class Hoge(NSObject):

  # xxx: 型は書いておきたい。Python コードとして渡すので`str` か？
  title: str = objc_property(object)
  
  # xxx: それか、`objc_property()` で定義しちゃうのか？
  #title: NSString = objc_property()

  @objc_method
  def initWithTitle_(
      self,
      title: ObjCInstance,  # xxx: `str` で来るはずだけど、`ObjCInstance` と書くべき？
  ) -> ObjCInstance:

    self = ObjCInstance(send_super(
      __class__,
      self,
      'init',
      restype=objc_id,
    ))

    if self is None:
      return

    # xxx: `objc_property(object)` としているが、メソッド引数のアノテーションが`ObjCInstance` となるので、少し気持ち悪いか？
    self.title = title

    return self


hoge = Hoge.alloc().initWithTitle_('ほげのタイトル')
```


