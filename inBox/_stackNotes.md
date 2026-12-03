もう面倒だから、全部書き落としていくか

# 📝 2026/11/29

## pystaRubiconModules について考える

[GitHub - pome-ta/pystaRubiconModules · GitHub](https://github.com/pome-ta/pystaRubiconModules/tree/main)


Pythonista3 であれば、無限に遡るから、モノmodule としてローカルから取って来れるけど、
a-Shell だと、参照top を固定してしまうから、そもそもの呼び方としても面倒か。。。


とはいえ、モノmodule としたい場合は、実験的な意味合いが強いから、あまり気にしなくてもいいか。。。？
エイリアスとして貼れたりするのかしら？





# 📝 2026/11/24

## rubicon-objc のa-shell / Pythonista3 実行整理

アプリ内のPython を使い、アプリのViewController からモーダルなどで、自身のViewController を表示させる。

## 問題点

Pythonista3 では、気軽に動くが、a-shell では落ちる
- 起動時
- 終了時（view が閉じたあと）

想定の域を出ないがアプリでのPython の実行挙動の違いがありそう

- Pythonista3
    - インタプリタを永続保持しているっぽい
- a-shell
    - `commandQueue` というバックグラウンドスレッドで実行
    - コマンドごとに使い捨てられるインタプリタ


## `loop` でPython をロック

`loop.run_forever()` で、loop に入り、`loop.stop()` でロックを終える。
`viewDidDisappear` がスマートっぽいけど、`dealloc` でとめることにした。

### 参照（？）

`dealloc` を実行させるために、`App` 自体をPython クラスから`NSObject` を継承したクラスへ変更。

`（@）autoreleasepool()` も検討したが、`del` が構文的に気持ち悪いので、
（あまり意味なさそうだが）

```python
  try:
    import gc
    gc.collect()
  except Exception as e:
    print('--- collect: error')
    print(f'{e}')
```

と、`gc` で処理ということにした。

また、`if __name__ == '__main__':` 以下のグローバルとなるところではなく、関数内で生成してしまった変数も、とりあえずで一層出来そうだったのでそのようにした。





# 📝 2026/11/23

a-shell は、`dealloc` が走らずに静かにPython が終了？

Pythonista3 は、グローバル的に変数が残ると、`dealloc` が走らない？



# 📝 2026/11/19

まだ、a-shell のrubicon 連続実行のことやってる

配列でメモリーリークさせちゃった方がいいんかな

# 📝 2026/11/16


## a-shell でrubicon の連続実行

```py
import ctypes

from pyrubicon.objc import SEL, ObjCClass, objc_method
from pyrubicon.objc.runtime import send_super
from pyrubicon.objc.eventloop import RubiconEventLoop, iOSLifecycle, CFLifecycle

UIApplication = ObjCClass("UIApplication")
UIViewController = ObjCClass("UIViewController")
UIColor = ObjCClass("UIColor")
NSObject = ObjCClass("NSObject")

ObjCClass.auto_rename = True

loop = RubiconEventLoop()


# auto_rename=True を付けておくと a-shell で何度実行してもエラーにならない
class MyViewController(UIViewController):

  @objc_method
  def viewDidLoad(self) -> None:
    send_super(
      __class__,
      self,
      'viewDidLoad',
      restype=None,
    )
    #self.view.backgroundColor = UIColor.systemTealColor
  @objc_method
  def viewDidDisappear_(self, animated: bool) -> None:
    send_super(
      __class__,
      self,
      'viewDidDisappear:',
      animated,
      restype=None,
      argtypes=[
        ctypes.c_bool,
      ],
    )

    if self.isBeingDismissed:
      print('hoge')
      loop.stop()


class ModalPresenter(NSObject):

  @objc_method
  def presentVC_(self, vc) -> None:
    '''
    sharedApplication = UIApplication.sharedApplication
    objectEnumerator = sharedApplication.connectedScenes.objectEnumerator()

    windowScene = next(_scene
                       for _scene in iter(objectEnumerator.nextObject, None)
                       if _scene.activationState == 0)

    rootViewController = windowScene.keyWindow.rootViewController
    '''

    vc.modalPresentationStyle = 1
    '''
    rootViewController.presentViewController(vc,
                                             animated=True,
                                             completion=None)

    '''

    app = UIApplication.sharedApplication
    rootVC = app.keyWindow.rootViewController
    while childVC := rootVC.presentedViewController:
      rootVC = childVC
    #mainVC = MyViewController.new().autorelease()

    rootVC.presentViewController_animated_completion_(vc, True, None)


if __name__ == "__main__":
  my_vc = MyViewController.alloc().init()
  presenter = ModalPresenter.alloc().init()
  presenter.performSelectorOnMainThread(
    SEL("presentVC:"),
    withObject=my_vc,
    waitUntilDone=False,
  )
  loop.run_forever()

```




# 📝 2026/11/12

これでinspector 開くとバグるの草


```py
def _clear_local_modules(
  base_dir: pathlib.Path,
  *dir_names: str,
) -> list[str]:
  """
  実行スクリプトと同じ階層の指定ディレクトリ（複数可）配下から
  読み込まれたモジュールのキャッシュを一括で削除する
  """

  # ターゲットディレクトリをすべて絶対パス化
  resolved_targets = [(base_dir / name).resolve() for name in dir_names]

  keys_to_delete = []

  for name, module in sys.modules.items():

    # 実ファイルを持たないモジュール(組み込み等)はスキップ (importに失敗した残骸(None)はスキップ)
    if not (mod_file := getattr(module, '__file__', None)):
      continue

    # パスを解決(シンボリックリンクなどを排除した絶対パス化)
    mod_path = pathlib.Path(mod_file).resolve()

    # 指定したターゲットディレクトリのいずれかの配下にあるか判定
    if any(mod_path.is_relative_to(t) for t in resolved_targets):
      keys_to_delete.append(name)

  # 該当したモジュールを sys.modules から一括削除
  for k in keys_to_delete:
    #del sys.modules[k]
    pass

  # 削除したモジュール名を返す(デバッグ確認用)
  return keys_to_delete

```

## deepwiki くん

```py
if __name__ == '__main__':
  try:
    import bootstrap

  except ModuleNotFoundError:
    import pathlib, runpy

    _SCRIPT_NAME = 'bootstrap.py'
    try:
      next(_script_path for _dir in pathlib.Path(__file__).resolve().parents
           if (_script_path := _dir / _SCRIPT_NAME).is_file())
    except StopIteration:
      raise FileNotFoundError(f'{_SCRIPT_NAME} not found')

    runpy.run_path(_script_path)

from ctypes import Structure, byref, cast, c_void_p
from pyrubicon.objc import ObjCClass, CGRectMake
from pyrubicon.objc.api import Block
from pyrubicon.objc.runtime import load_library

libSystem = load_library("System")
libdispatch = libSystem


# dispatch_get_main_queue() はインライン関数 → 変数 _dispatch_main_q を直接取る
class struct_dispatch_queue_s(Structure):
  pass  # opaque


_dispatch_main_q = struct_dispatch_queue_s.in_dll(libdispatch,
                                                  "_dispatch_main_q")
main_queue = cast(byref(_dispatch_main_q), c_void_p)  # &_dispatch_main_q

libdispatch.dispatch_async.restype = None
libdispatch.dispatch_async.argtypes = [c_void_p, c_void_p]

UIKit = load_library("UIKit")

UIApplication = ObjCClass("UIApplication")
UIViewController = ObjCClass("UIViewController")
UILabel = ObjCClass("UILabel")
UIColor = ObjCClass("UIColor")


def _present(result):
  vc = UIViewController.alloc().init()
  vc.view.backgroundColor = UIColor.whiteColor

  label = UILabel.alloc().initWithFrame(CGRectMake(20, 100, 280, 40))
  label.text = f"処理結果: {result}"
  vc.view.addSubview(label)

  root = UIApplication.sharedApplication.keyWindow.rootViewController
  while root.presentedViewController is not None:
    root = root.presentedViewController

  root.presentViewController(vc, animated=True, completion=None)


def present_result_modal(result):
  # void(^)(void) 相当: 引数なし・戻り値なしのクロージャにする
  block = Block(lambda: _present(result), None)
  libdispatch.dispatch_async(main_queue, block)


def run_some_process():
  return 42


present_result_modal(run_some_process())

```



# 📝 2026/11/12

storyboard と考え方は、一旦放置し、出せる状態を目指すか


# 📝 2026/11/11

## rubicon objc をなかなか忘れてる

まずできそうなところから？


rubicon リハビリか

## 整理

storyboard 用に描画する用と、baseTableViewController と、どんな順番や？


`CustomTableViewCell` は作る必要があり？ほんま？

### storyboard

コードで全部書きたい。過去不要としているものはなぜ不要？

テーブルが出れば必要か？


## ディレクトリ

```
UIKitCatalog
├── README.md
│
├── UIKitCatalog
│   ├── UIKitCatalog.entitlements
│   │
│   ├── Application
│   │   ├── AppDelegate.swift
│   │   ├── SceneDelegate.swift
│   │   ├── OutlineViewController.swift
│   │   ├── CaseElement.swift
│   │   └── BaseTableViewController.swift
│   │
│   ├── Controls
│   │   ├── Button
│   │   │   ├── ButtonViewController.swift
│   │   │   ├── ButtonViewController+Configs.swift
│   │   │   └── ButtonViewController.storyboard
│   │   │
│   │   ├── Menu Button
│   │   │   ├── MenuButtonViewController.swift
│   │   │   └── MenuButtonViewController.storyboard
│   │   │
│   │   ├── Pointer Interaction Button
│   │   │   ├── PointerInteractionButtonViewController.swift
│   │   │   └── PointerInteractionButtonViewController.storyboard
│   │   │
│   │   ├── Page Control
│   │   │   ├── DefaultPageControlViewController.swift
│   │   │   ├── CustomPageControlViewController.swift
│   │   │   ├── CustomPageControlViewController.storyboard
│   │   │   └── DefaultPageControlViewController.storyboard
│   │   │
│   │   ├── Search
│   │   │   ├── DefaultSearchBarViewController.swift
│   │   │   ├── CustomSearchBarViewController.swift
│   │   │   ├── CustomSearchBarViewController.storyboard
│   │   │   └── DefaultSearchBarViewController.storyboard
│   │   │
│   │   ├── Segmented
│   │   │   ├── SegmentedControlViewController.swift
│   │   │   └── SegmentedControlViewController.storyboard
│   │   │
│   │   ├── Slider
│   │   │   ├── SliderViewController.swift
│   │   │   └── SliderViewController.storyboard
│   │   │
│   │   ├── Stepper
│   │   │   ├── StepperViewController.swift
│   │   │   └── StepperViewController.storyboard
│   │   │
│   │   ├── Switch
│   │   │   ├── SwitchViewController.swift
│   │   │   └── SwitchViewController.storyboard
│   │   │
│   │   └── TextField
│   │       ├── TextFieldViewController.swift
│   │       └── TextFieldViewController.storyboard
│   │
│   ├── Views
│   │   ├── ActivityIndicator
│   │   │   ├── ActivityIndicatorViewController.swift
│   │   │   └── ActivityIndicatorViewController.storyboard
│   │   │
│   │   ├── AlertControllerViewController.swift
│   │   ├── AlertControllerViewController.storyboard
│   │   ├── TextViewController.swift
│   │   ├── TextViewController.storyboard
│   │   │
│   │   ├── Image View
│   │   │   ├── ImageViewController.swift
│   │   │   ├── ImageViewController.storyboard
│   │   │   ├── SymbolViewController.swift
│   │   │   └── SymbolViewController.storyboard
│   │   │
│   │   ├── ProgressView
│   │   │   ├── ProgressViewController.swift
│   │   │   └── ProgressViewController.storyboard
│   │   │
│   │   ├── StackViewController.swift
│   │   ├── StackViewController.storyboard
│   │   │
│   │   ├── Toolbar
│   │   │   ├── DefaultToolbarViewController.swift
│   │   │   ├── TintedToolbarViewController.swift
│   │   │   ├── CustomToolbarViewController.swift
│   │   │   ├── CustomToolbarViewController.storyboard
│   │   │   ├── DefaultToolbarViewController.storyboard
│   │   │   └── TintedToolbarViewController.storyboard
│   │   │
│   │   ├── VisualEffectViewController.swift
│   │   ├── VisualEffectViewController.storyboard
│   │   ├── WebViewController.swift
│   │   └── WebViewController.storyboard
│   │
│   ├── Pickers
│   │   ├── DatePickerController.swift
│   │   ├── DatePickerController.storyboard
│   │   ├── PickerViewController.swift
│   │   ├── PickerViewController.storyboard
│   │   ├── ColorPickerViewController.swift
│   │   ├── ColorPickerViewController.storyboard
│   │   ├── FontPickerViewController.swift
│   │   ├── FontPickerViewController.storyboard
│   │   ├── ImagePickerViewController.swift
│   │   └── ImagePickerViewController.storyboard
│   │
│   ├── Assets.xcassets
│   │
│   └── Supporting Files
│       ├── UIKitCatalog-Info.plist
│       ├── Main.storyboard
│       ├── LaunchScreen.storyboard
│       ├── content.html
│       ├── InfoPlist.strings
│       ├── Localizable.strings
│       ├── Localizable.stringsdict
│       └── Credits.rtf
│
├── Products
│   └── UIKitCatalog.app
│
├── Frameworks
│   └── WebKit.framework
│
├── Configuration
│   └── SampleCode.xcconfig
│
└── LICENSE
    └── LICENSE.txt
```

# 📝 2026/11/08

## Pythonista3 とa-shell のマルチ環境でのimport 依存関係

- root ディレクトリに、`bootstrap.py` を設置
- a-shell （コマンド実行）では、rootディレクトリで`python -m main`

# 📝 2026/11/06


[ pystaUIKitCatalogChallenge:](https://github.com/pome-ta/pystaUIKitCatalogChallenge) 書き換えるために、branch を切りtag をつけた


## ディレクトリ構成

Python のモジュールpath 関係で、考える必要あるかも

### `project.pbxproj`

```
(Project Root)
├── README.md
├── UIKitCatalog (フォルダグループ)
│   ├── UIKitCatalog.entitlements
│   ├── Application (フォルダグループ)
│   │   ├── AppDelegate.swift
│   │   ├── SceneDelegate.swift
│   │   ├── OutlineViewController.swift
│   │   ├── CaseElement.swift
│   │   └── BaseTableViewController.swift
│   ├── Controls (フォルダグループ)
│   │   ├── Button
│   │   ├── Menu Button
│   │   ├── Pointer Interaction Button
│   │   ├── Page Control
│   │   ├── Search
│   │   ├── Segmented
│   │   ├── Slider
│   │   ├── Stepper
│   │   ├── Switch
│   │   └── TextField
│   ├── Views (フォルダグループ)
│   │   ├── ActivityIndicator
│   │   ├── AlertControllerViewController.swift
│   │   ├── AlertControllerViewController.storyboard
│   │   ├── TextViewController.swift
│   │   ├── TextViewController.storyboard
│   │   ├── Image View
│   │   ├── ProgressView
│   │   ├── StackViewController.swift
│   │   ├── StackViewController.storyboard
│   │   ├── Toolbar
│   │   ├── VisualEffectViewController.swift
│   │   ├── VisualEffectViewController.storyboard
│   │   ├── WebViewController.swift
│   │   └── WebViewController.storyboard
│   ├── Pickers (フォルダグループ)
│   │   ├── DatePickerController.swift
│   │   ├── DatePickerController.storyboard
│   │   ├── PickerViewController.swift
│   │   ├── PickerViewController.storyboard
│   │   ├── ColorPickerViewController.swift
│   │   ├── ColorPickerViewController.storyboard
│   │   ├── FontPickerViewController.swift
│   │   ├── FontPickerViewController.storyboard
│   │   ├── ImagePickerViewController.swift
│   │   └── ImagePickerViewController.storyboard
│   ├── Assets.xcassets
│   └── Supporting Files (フォルダグループ)
│       ├── UIKitCatalog-Info.plist
│       ├── Main.storyboard
│       ├── LaunchScreen.storyboard
│       ├── content.html
│       ├── InfoPlist.strings
│       ├── Localizable.strings
│       ├── Localizable.stringsdict
│       └── Credits.rtf
├── Products (フォルダグループ)
│   └── UIKitCatalog.app
├── Frameworks (フォルダグループ)
│   └── WebKit.framework
├── Configuration (フォルダグループ)
│   └── SampleCode.xcconfig
└── LICENSE (フォルダグループ)
    └── LICENSE.txt
```


### `pystaUIKitCatalogChallenge`

```
pystaUIKitCatalogChallenge (root)
├── README.md
├── pystaRubiconModules (git submodule)

```


#### 下書き

pystaUIKitCatalogChallenge(root)
- README.md
- pystaRubiconModules (git submodule)
- catalog
    - __init__.py
    - __main__.py



## a-shell


Python はvenv できるんやな

```
Package           Version
----------------- ----------
appnope           0.1.4
asttokens         3.0.0
attrs             25.4.0
backcall          0.2.0
build             1.3.0
certifi           2026.10.19
cffi              1.17.1
cryptography      3.4.8
curl_cffi         0.15.1
Cython            3.0.11
decorator         5.2.1
executing         2.2.1
html5lib          1.1
ipython           8.36.0
ipython-genutils  0.2.0
jedi              0.19.2
lxml              6.0.1
MarkupSafe        3.0.2
matplotlib-inline 0.1.7
packaging         25.0
parso             0.8.5
pexpect           4.9.0
pickleshare       0.7.5
pip               26.2.2
prompt_toolkit    3.0.52
ptyprocess        0.7.0
pure_eval         0.2.3
pycparser         2.23
pycryptodome      3.23.0
pycryptodomex     3.23.0
Pygments          2.19.2
pyproject_hooks   1.2.0
regex             2025.9.18
semantic-version  2.10.0
setuptools        80.9.0
setuptools-rust   1.12.0
setuptools-scm    9.2.0
six               1.17.0
stack-data        0.6.3
traitlets         5.14.3
urllib3           2.5.0
wcwidth           0.2.14
webencodings      0.5.1
wheel             0.45.1

```


```
Package           Version
----------------- ----------
appnope           0.1.4
asttokens         3.0.0
attrs             25.4.0
backcall          0.2.0
build             1.3.0
certifi           2026.10.19
cffi              1.17.1
cryptography      3.4.8
curl_cffi         0.15.1
Cython            3.0.11
decorator         5.2.1
executing         2.2.1
html5lib          1.1
ipython           8.36.0
ipython-genutils  0.2.0
jedi              0.19.2
lxml              6.0.1
MarkupSafe        3.0.2
matplotlib-inline 0.1.7
packaging         25.0
parso             0.8.5
pexpect           4.9.0
pickleshare       0.7.5
pip               26.2.2
prompt_toolkit    3.0.52
ptyprocess        0.7.0
pure_eval         0.2.3
pycparser         2.23
pycryptodome      3.23.0
pycryptodomex     3.23.0
Pygments          2.19.2
pyproject_hooks   1.2.0
regex             2025.9.18
rubicon-objc      0.5.7
semantic-version  2.10.0
setuptools        80.9.0
setuptools-rust   1.12.0
setuptools-scm    9.2.0
six               1.17.0
stack-data        0.6.3
traitlets         5.14.3
urllib3           2.5.0
wcwidth           0.2.14
webencodings      0.5.1
wheel             0.45.1

```

問題なさそう？


# 📝 2026/11/05


## アドカレの勝算を考える

- rubicon でUIKit catalog
- 記事のペース分配
    - 実装準備と項目
- a-shell とPythonista3
    - macOS からも
- Qiita CLI のアプデやら、管理やら


### 懸念

- macOS 上での起動が安定するか
- コード全体の書き換えが頻繁するか
- 別途りぽリポジトリ作りたいが、まだ固まってない感じ
- テストディレクトリの位置とか
- こっちで定義し直す要素の分類とメモ

### いや、なんなら

- 昔のままを出すか？
    - ダメでした、落ちるやつある

## 結論

2027年めざす（マ？


# 📝 2026/11/04


もしも、アドカレやるなら、、、

- rubicon- objc
- UIKitCatalog
- 分割方法の工夫で、前よりは楽に？
- 





## 目的

- 完全理解を目指しません！
- 「何をしているか」「何をしたいのか」を（なんとなく）感じ取れる程度で問題ありません
- 知識のインデックスを蓄える


## 概要

初回の3回では、「点・線・面」をキーワードに勉強会を実施。


## はじめに

スプレッドシートの「関数」勉強会を実施します（「関数」を強調しておきます）。
スプレッドシートというアプリケーション（機能）は、（代々続く人間様の欲望の業により）様々な機能があります。網羅的に理解しようとすると、迷子になり意欲が減退するので、まずは「関数」にフォーカスして勉強会を進めます。
勉強会を進めていく中で、みなさんのニーズに沿った内容に軌道修正ができればいいなと考えています。



全体を俯瞰し、即座にフォーカスを関数に移行します。

### スプレッドシート

- ソフト（アプリケーション）
    - 表計算ソフト
        - Excel
            - アプリをインストール
            - （Web上）
                - Microsoft
        - スプレッドシート
            - Web 上
                - Google
        - 他にいろいろ

「表」で「計算」をするアプリ。


## 「点」

### そもそも「関数」とは？

「何か」を入れたら「結果」が出てくる。

- 何か： 
    - 我々が指定・操作可能
    - 入れる「種類」は要チェック！
- 結果：
    - 期待するもの
    - 我々は（その時）考えなくていい
        - そのため事前に「関数」の選択が必要
        - エラーは「エラー」が「出て」いる（ありがたい）

超絶ざっくりですが`名前()` を「関数」と呼びましょう。
ex1： `=1 + 2` これは、計算（演算）式。

`=名前(何か)` ： 関数式


#### 例

##### 足し算

```
=SUM(1, 2)
```

> `3`

```
=SUM(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
```

> `55`


### 1つの点 = セル

まだ、「点」の話には入っていません。なぜならば「例」の関数（式）は、直接数値を打ち込んでいるからです！
表計算ソフトは、



- 型を意識
- 1つのセルが変われば結果が変わる



- みなさんに沿う例えをいれていきたいけど、例えは例えなので。。。補佐的に、、、
- 





# 📝 2026/10/31


## Tone.js とWebAudioAPI （AudioWorklet）



```js
/*
const WORKLET_URL = new URL(
  './combined-processor.worklet.js',
  import.meta.url,
);
let loadPromise = null;

export function loadWorklet(context) {
  if (!loadPromise) {
    loadPromise = context.addAudioWorkletModule(WORKLET_URL);
  }
  return loadPromise;
}
*/

const WORKLET_URL = new URL(
  './combined-processor.worklet.js',
  import.meta.url,
);
const loadPromises = new WeakMap(); // BaseContext -> Promise<void>

export function loadWorklet(context) {
  console.log(loadPromises)
  let p = loadPromises.get(context);
  if (!p) {
    p = context.addAudioWorkletModule(WORKLET_URL.href);
    loadPromises.set(context, p);
  }
  return p;
}
```

# 📝2026/10/17

## Tone.js まとめ

p5.js とTone.js の共存

### （自己実装で）仮確定なもの

#### `Tone.Offline`

- ドラムなどのワンショットを作成
- `Tone.Sampler` で鳴らす
- `Tone.Player(s)` は、velocity 表現が面倒なため
- `await` は、`p.setup = async () => {}` 内で処理


#### `Tone.Channel` 等の音量関係

- 要素 -> `Tone.Gain` （or `Tone.Volume` ） -> `Tone.Channel`
    - `Tone.Channel` がモノラル・ステレオの関係で、`-3db` 下がる
    - 変に冗長なため、中間は`Tone.Gain` （or `Tone.Volume` ） で接続
- なんとなく。。。
    - 表側の方は、`Tone.Volume` として、設定時には`Tone.Gain` としてる（倍率処理とか楽かと）

#### `.connect` 接続

- 直列
    - `.chain` で、複数接続を想定
    - `...[].filter((n) => n),` で、接続したい要素の確保
    - 最後に、音量関係のnode を置く
        - 配列内に入れないのは、必須であるから
- 並列 （`fan` ではなく）
    - `Tone.fanIn`
        - 最後の配列要素にて、追加操作したい場合には、`new Tone.Gain().chain()` と直列で
- `.connect` は、単体だから使いたいと思う頻度は少ない状態
    - 配列内は、自動formatter 対策として、`//` コメントを挿し強制的に改行


### 要調査

#### `Tone.Emitter`

なんとなく、`transport.scheduleOnce` と組み合わせをして`Tone.Sequence` の開始としている。
が、呼ぶ位置の関係で（多分）発火時には過去のスケジュールを指定してしまっているかも。


#### そもそも問題

- daw の経験
- エフェクトの活用
- オーディオ操作も視野に入れたいけど、私のこだわり的にギガがダメになりそう

### 今後の想定

#### ライブコーディング

- ライブコーディングするには、書く要素が多すぎる
- そもそも、他のライブコーディング環境を触っていない
- `Tone.Emitter` と、`transport.scheduleOnce` 関係が解決していない
- GUI が描画できるようになると、少し変わるかしら？

#### `AudioWorklet`

- ゴリゴリと期待する内容を書いてしまってもいいのでは？と
- 処理が重そうだったり、`Tone.Offline` 管理だと、恩恵が少ないかも

#### `Math.random` にseed 無い問題

- `Tone.Noise` を使う場合、音色がガチャになる
- 固定でrandom を出せるか。。。
- でも、そうなると`Tone.Noise` が使えない
- そもそも、乱数生成を悩むような状態ではない


## シーケンス逃し

```js
// [null, 1, -1, 0.7],
[-0.4, 1],
// [null, 1, -1, 0.7],
// [null, 1],
//
[null, 1, -1, 0.7],
[-0.4, 1],
// [null, 1, -1, 0.7],
[null, -1, 0.7, -0.6],
```


# 📝2026/09/27

## 書きまとめ

Tone.js をまとめていかないとな。作曲センスがないから、仕組みをたくさん作っていった方がええか


### ライブコーディングとして

なんだかんだで、切り替えができた方がいいけど、わざわざこーどとしてマルっと書く必要があるのかしら？

てか、devtool でのエラー確認とかが難しいのよな


## おもろなやつ

[mono82](https://mono82.netlify.app/)

[ScopeCoding](https://kurogedelic.github.io/scope/)



## `Tone.Offline` を使うば場合、、、

 buffer 管理面倒やな


# 📝 2026/09/24


[GitHub - pome-ta/cm6tonejs4p5jsv2playground · GitHub](https://github.com/pome-ta/cm6tonejs4p5jsv2playground)

Tone.js がメインとなってp5.js が蔑ろになってたので、ほぼクローンな状態で、Tone.js 検証用として引越し。


Tone.js 仕様のメモ的なものを残しておかないと、、、（私が忘れる

# 📝 2026/08/23

## rubicon-objc


```
`api`, `runtime` and `types` are only included for clarity. They are not strictly necessary, because the from-imports below also import the types and runtime modules and implicitly add them to the rubicon.objc namespace.
#
# The import of collections is important, however. The classes from collections are not meant to be used directly, instead they are registered with the runtime module (using the for_objcclass decorator) so they are used in place of ObjCInstance when representing Foundation collections in Python. If this module is not imported, the registration will not take place, and Foundation collections will not support the expected methods/operators in Python!

```

```
`api`、`runtime`、および `types` は、分かりやすくするためにのみ含まれています。以下の `from-imports` でも `types` および `runtime` モジュールがインポートされ、暗黙的に `rubicon.objc` 名前空間に追加されるため、これらは厳密には必須ではありません。
#
# ただし、collections のインポートは重要です。collections に含まれるクラスは直接使用されることを意図したものではなく、（for_objcclass デコレータを使用して）ランタイムモジュールに登録されることで、Python で Foundation コレクションを表現する際に ObjCInstance の代わりに使用されるようになっています。このモジュールをインポートしないと、登録が行われず、Foundation コレクションは Python で期待されるメソッドや演算子をサポートしなくなります！


DeepLで翻訳しました (https://dee.pl/app)
```


# 📝 2026/08/16

p5.js のplayground で実装したmodule たちのメモ

## p5.js のメソッドのインターセプト（？）

```js
  #hookWindowResized() {
    const originalWindowResized = this.#p.windowResized;
    this.#p.windowResized = (...args) => {
      originalWindowResized?.apply(this.#p, args);
      this.#setBaseAttributes();
    };
  }
```


```js
const sketch = (p) => {
  // ここで定義されると、
  // `setup` や`draw` で上書きされて無効される
}
```


## `TapIndicator.js`

`p.setup` で、`draw` をインターセプト。
`new p5(sketch);` 定義で上書きされないようなガードを`.setup` に持たせている



## `SpectrumAnalyzer.js`

v1 時のp5.sound は、`AnalyserNode.getByteFrequencyData()` と、`Uint8Array` 配列 で返っていたみたいだが、`AnalyserNode.getFloatFrequencyData()` と`Float32Array` 配列が返るように。

```js
        this.analyzer = new ToneFFT({
            size: this.fftSize,
            normalRange: true,
        });
```

と、`normalRange: true` で指定されている。

また、`db` の数値出しに関して、色々低く出るので、

```
  // todo: db 調整
  //   - 0.42 : ブラックマン窓による減衰
  //   - 0.5  : 正/負の周波数へのエネルギー分裂
```

と、調整してみている。


# 📝 2026/08/15

## p5.sound とTone.js の使い分け

fft 以外はtone でいいかも？
何かと、考え方を切り替えるのも面倒そう。

- p5.sound
- Tone.js
- Web Audio API

と、原因色々あるの面倒だし



# 📝 2026/08/12


[standardized-audio-context CDN by jsDelivr - A CDN for npm and GitHub](https://www.jsdelivr.com/package/npm/standardized-audio-context)



# 📝 2026/08/10

## スペクトラムアナライザのパフォーマンス

### コード

```js
    const types = ['sine', 'triangle', 'sawtooth', 'square'];

    mainOsc = new p5.Oscillator(440, types[0]);
    mainOsc.amp(0.8);
    mainOsc.disconnect();

    lfo = new p5.Oscillator(0.1, 'sine'); // 速さ
    lfo.amp(360); // 幅
    lfo.disconnect();

    subOsc = new p5.Oscillator(880, types[2]);
    subOsc.amp(0.3);
    subOsc.disconnect();

    mainMixer = new p5.Gain();
    lfo.node.connect(mainOsc.node.frequency);
    mainOsc.connect(mainMixer);
    subOsc.connect(mainMixer);

    lfo.start();
    mainOsc.start();
    subOsc.start();

```

### 01

```
ave: 3.712500000000015
max: 6
min: 2
```

```
ave: 3.720833333333248
max: 6
min: 1.9999999999990905
```

```
ave: 3.779166666666718
max: 6
min: 2
```

```
ave: 3.824999999999926
max: 6
min: 2
```


```
ave: 3.8083333333332954
max: 6
min: 1.9999999999990905
```


```
ave: 4.0333333333333865
max: 6.000000000000455
min: 2.9999999999990905
```

```
ave: 3.858333333333356
max: 6.0000000000009095
min: 2
```

### 02

```
ave: 3.8041666666666476
max: 6.000000000000455
min: 2
```


```
ave: 3.662499999999947
max: 14
min: 1.9999999999990905
```

```
ave: 3.95416666666668
max: 8
min: 2.9999999999990905
```

```
ave: 3.79166666666671
max: 12
min: 1.9999999999995453
```

```
ave: 3.824999999999945
max: 6
min: 1.9999999999990905
```


```
ave: 3.8416666666666135
max: 18
min: 2
```


```
ave: 3.7958333333332708
max: 20
min: 2
```

```
ave: 3.787499999999964
max: 8
min: 2
```

### 03

```
ave: 4.070833333333271
max: 5.0000000000009095
min: 2.9999999999990905
```


```
ave: 4.008333333333227
max: 5.000000000000455
min: 2.9999999999990905
```

```
ave: 3.6749999999999394
max: 5.0000000000009095
min: 1.9999999999990905
```


```
ave: 3.8291666666667408
max: 14
min: 1.9999999999995453
```

```
ave: 3.7666666666666893
max: 5.0000000000009095
min: 2
```

```
ave: 3.754166666666623
max: 6.0000000000009095
min: 1.9999999999990905
```

```
ave: 4.004166666666745
max: 5.0000000000009095
min: 2.9999999999995453
```

```
ave: 3.76666666666672
max: 7
min: 1.0000000000004547
```


```
ave: 3.883333333333396
max: 5.0000000000009095
min: 2
```

```
ave: 3.833333333333432
max: 6
min: 2
```

# 📝 2026/08/08

## スペクトラムアナライザのパフォーマンス

### 01

```
ave: 3.8666666666666836
max: 8
min: 2
```

```
ave: 3.691666666666644
max: 22.000000000000455
min: 1.9999999999995453
```

```
ave: 3.8833333333332556
max: 6.0000000000009095
min: 2.9999999999990905
```

```
ave: 3.8624999999999905
max: 15
min: 2
```

```
ave: 3.8374999999999604
max: 6.000000000000455
min: 2
```

```
ave: 3.816666666666733
max: 6.0000000000009095
min: 2.9999999999990905
```


### 02

```
ave: 4.012499999999911
max: 6.0000000000009095
min: 2.9999999999990905
```

```
ave: 3.8583333333332517
max: 16
min: 2.9999999999990905
```


```
ave: 3.829166666666659
max: 5.000000000000455
min: 2.9999999999990905
```

```
ave: 3.629166666666608
max: 17.00000000000091
min: 2
```

```
ave: 3.9208333333334298
max: 7
min: 2.9999999999990905
```

`import SpectrumAnalyzer from 'modules/SpectrumAnalyzer01.js';`

```js
    const types = ['sine', 'triangle', 'sawtooth', 'square'];

    mainOsc = new p5.Oscillator(440 + p.random() * 440, types[0]);
    mainOsc.amp(0.8);
    mainOsc.disconnect();

    lfo = new p5.Oscillator(0.1, 'sine'); // 速さ
    lfo.amp(200); // 幅
    lfo.disconnect();

    subOsc = new p5.Oscillator(880 + p.random() * 440, types[2]);
    subOsc.amp(0.3);
    subOsc.disconnect();

    mainMixer = new p5.Gain();
    lfo.node.connect(mainOsc.node.frequency);
    mainOsc.connect(mainMixer);
    subOsc.connect(mainMixer);

    lfo.start();
    mainOsc.start();
    subOsc.start();

```


# 📝 2026/08/02

## FFT

### 旧`p5.sound`

```js
[p5.js-sound/src/fft.js at main · processing/p5.js-sound · GitHub](https://github.com/processing/p5.js-sound/blob/main/src/fft.js)


import p5sound from './main';

/**
 *  <p>FFT (Fast Fourier Transform) is an analysis algorithm that
 *  isolates individual
 *  <a href="https://en.wikipedia.org/wiki/Audio_frequency">
 *  audio frequencies</a> within a waveform.</p>
 *
 *  <p>Once instantiated, a p5.FFT object can return an array based on
 *  two types of analyses: <br> • <code>FFT.waveform()</code> computes
 *  amplitude values along the time domain. The array indices correspond
 *  to samples across a brief moment in time. Each value represents
 *  amplitude of the waveform at that sample of time.<br>
 *  • <code>FFT.analyze() </code> computes amplitude values along the
 *  frequency domain. The array indices correspond to frequencies (i.e.
 *  pitches), from the lowest to the highest that humans can hear. Each
 *  value represents amplitude at that slice of the frequency spectrum.
 *  Use with <code>getEnergy()</code> to measure amplitude at specific
 *  frequencies, or within a range of frequencies. </p>
 *
 *  <p>FFT analyzes a very short snapshot of sound called a sample
 *  buffer. It returns an array of amplitude measurements, referred
 *  to as <code>bins</code>. The array is 1024 bins long by default.
 *  You can change the bin array length, but it must be a power of 2
 *  between 16 and 1024 in order for the FFT algorithm to function
 *  correctly. The actual size of the FFT buffer is twice the
 *  number of bins, so given a standard sample rate, the buffer is
 *  2048/44100 seconds long.</p>
 *
 *
 *  @class p5.FFT
 *  @constructor
 *  @param {Number} [smoothing]   Smooth results of Freq Spectrum.
 *                                0.0 < smoothing < 1.0.
 *                                Defaults to 0.8.
 *  @param {Number} [bins]    Length of resulting array.
 *                            Must be a power of two between
 *                            16 and 1024. Defaults to 1024.
 *  @example
 *  <div><code>
 *  function preload(){
 *    sound = loadSound('assets/Damscray_DancingTiger.mp3');
 *  }
 *
 *  function setup(){
 *    let cnv = createCanvas(100,100);
 *    cnv.mouseClicked(togglePlay);
 *    fft = new p5.FFT();
 *    sound.amp(0.2);
 *  }
 *
 *  function draw(){
 *    background(220);
 *
 *    let spectrum = fft.analyze();
 *    noStroke();
 *    fill(255, 0, 255);
 *    for (let i = 0; i< spectrum.length; i++){
 *      let x = map(i, 0, spectrum.length, 0, width);
 *      let h = -height + map(spectrum[i], 0, 255, height, 0);
 *      rect(x, height, width / spectrum.length, h )
 *    }
 *
 *    let waveform = fft.waveform();
 *    noFill();
 *    beginShape();
 *    stroke(20);
 *    for (let i = 0; i < waveform.length; i++){
 *      let x = map(i, 0, waveform.length, 0, width);
 *      let y = map( waveform[i], -1, 1, 0, height);
 *      vertex(x,y);
 *    }
 *    endShape();
 *
 *    text('tap to play', 20, 20);
 *  }
 *
 *  function togglePlay() {
 *    if (sound.isPlaying()) {
 *      sound.pause();
 *    } else {
 *      sound.loop();
 *    }
 *  }
 *  </code></div>
 */
class FFT {
  constructor(smoothing, bins) {
    this.input = this.analyser = p5sound.audiocontext.createAnalyser();

    Object.defineProperties(this, {
      bins: {
        get: function () {
          return this.analyser.fftSize / 2;
        },
        set: function (b) {
          this.analyser.fftSize = b * 2;
        },
        configurable: true,
        enumerable: true,
      },
      smoothing: {
        get: function () {
          return this.analyser.smoothingTimeConstant;
        },
        set: function (s) {
          this.analyser.smoothingTimeConstant = s;
        },
        configurable: true,
        enumerable: true,
      },
    });

    // set default smoothing and bins
    this.smooth(smoothing);
    this.bins = bins || 1024;

    // default connections to p5sound fftMeter
    p5sound.fftMeter.connect(this.analyser);

    this.freqDomain = new Uint8Array(this.analyser.frequencyBinCount);
    this.timeDomain = new Uint8Array(this.analyser.frequencyBinCount);

    // predefined frequency ranges, these will be tweakable
    this.bass = [20, 140];
    this.lowMid = [140, 400];
    this.mid = [400, 2600];
    this.highMid = [2600, 5200];
    this.treble = [5200, 14000];

    // add this p5.SoundFile to the soundArray
    p5sound.soundArray.push(this);
  }

  /**
   *  Set the input source for the FFT analysis. If no source is
   *  provided, FFT will analyze all sound in the sketch.
   *
   *  @method  setInput
   *  @for p5.FFT
   *  @param {Object} [source] p5.sound object (or web audio API source node)
   */
  setInput(source) {
    if (!source) {
      p5sound.fftMeter.connect(this.analyser);
    } else {
      if (source.output) {
        source.output.connect(this.analyser);
      } else if (source.connect) {
        source.connect(this.analyser);
      }
      p5sound.fftMeter.disconnect();
    }
  }

  /**
   *  Returns an array of amplitude values (between -1.0 and +1.0) that represent
   *  a snapshot of amplitude readings in a single buffer. Length will be
   *  equal to bins (defaults to 1024). Can be used to draw the waveform
   *  of a sound.
   *
   *  @method waveform
   *  @for p5.FFT
   *  @param {Number} [bins]    Must be a power of two between
   *                            16 and 1024. Defaults to 1024.
   *  @param {String} [precision] If any value is provided, will return results
   *                              in a Float32 Array which is more precise
   *                              than a regular array.
   *  @return {Array}  Array    Array of amplitude values (-1 to 1)
   *                            over time. Array length = bins.
   *
   */
  waveform() {
    var mode;
    var normalArray = new Array();

    for (var i = 0; i < arguments.length; i++) {
      if (typeof arguments[i] === 'number') {
        this.bins = arguments[i];
      }
      if (typeof arguments[i] === 'string') {
        mode = arguments[i];
      }
    }

    // getFloatFrequencyData doesnt work in Safari as of 5/2015
    if (mode && !p5.prototype._isSafari()) {
      timeToFloat(this, this.timeDomain);
      this.analyser.getFloatTimeDomainData(this.timeDomain);
      return this.timeDomain;
    } else {
      timeToInt(this, this.timeDomain);
      this.analyser.getByteTimeDomainData(this.timeDomain);
      for (var j = 0; j < this.timeDomain.length; j++) {
        var scaled = p5.prototype.map(this.timeDomain[j], 0, 255, -1, 1);
        normalArray.push(scaled);
      }
      return normalArray;
    }
  }

  /**
   *  Returns an array of amplitude values (between 0 and 255)
   *  across the frequency spectrum. Length is equal to FFT bins
   *  (1024 by default). The array indices correspond to frequencies
   *  (i.e. pitches), from the lowest to the highest that humans can
   *  hear. Each value represents amplitude at that slice of the
   *  frequency spectrum. Must be called prior to using
   *  <code>getEnergy()</code>.
   *
   *  @method analyze
   *  @for p5.FFT
   *  @param {Number} [bins]    Must be a power of two between
   *                             16 and 1024. Defaults to 1024.
   *  @param {Number} [scale]    If "dB," returns decibel
   *                             float measurements between
   *                             -140 and 0 (max).
   *                             Otherwise returns integers from 0-255.
   *  @return {Array} spectrum    Array of energy (amplitude/volume)
   *                              values across the frequency spectrum.
   *                              Lowest energy (silence) = 0, highest
   *                              possible is 255.
   *  @example
   *  <div><code>
   *  let osc, fft;
   *
   *  function setup(){
   *    let cnv = createCanvas(100,100);
   *    cnv.mousePressed(startSound);
   *    osc = new p5.Oscillator();
   *    osc.amp(0);
   *    fft = new p5.FFT();
   *  }
   *
   *  function draw(){
   *    background(220);
   *
   *    let freq = map(mouseX, 0, windowWidth, 20, 10000);
   *    freq = constrain(freq, 1, 20000);
   *    osc.freq(freq);
   *
   *    let spectrum = fft.analyze();
   *    noStroke();
   *    fill(255, 0, 255);
   *    for (let i = 0; i< spectrum.length; i++){
   *      let x = map(i, 0, spectrum.length, 0, width);
   *      let h = -height + map(spectrum[i], 0, 255, height, 0);
   *      rect(x, height, width / spectrum.length, h );
   *    }
   *
   *    stroke(255);
   *    if (!osc.started) {
   *      text('tap here and drag to change frequency', 10, 20, width - 20);
   *    } else {
   *      text(round(freq)+'Hz', 10, 20);
   *    }
   *  }
   *
   *  function startSound() {
   *    osc.start();
   *    osc.amp(0.5, 0.2);
   *  }
   *
   *  function mouseReleased() {
   *    osc.amp(0, 0.2);
   *  }
   *  </code></div>
   *
   *
   */
  analyze() {
    var mode;

    for (var i = 0; i < arguments.length; i++) {
      if (typeof arguments[i] === 'number') {
        this.bins = arguments[i];
      }
      if (typeof arguments[i] === 'string') {
        mode = arguments[i];
      }
    }

    if (mode && mode.toLowerCase() === 'db') {
      freqToFloat(this);
      this.analyser.getFloatFrequencyData(this.freqDomain);
      return this.freqDomain;
    } else {
      freqToInt(this, this.freqDomain);
      this.analyser.getByteFrequencyData(this.freqDomain);
      var normalArray = Array.apply([], this.freqDomain);

      return normalArray;
    }
  }

  /**
   *  Returns the amount of energy (volume) at a specific
   *  <a href="https://en.wikipedia.org/wiki/Audio_frequency" target="_blank">
   *  frequency</a>, or the average amount of energy between two
   *  frequencies. Accepts Number(s) corresponding
   *  to frequency (in Hz) (frequency must be >= 0), or a "string" corresponding to predefined
   *  frequency ranges ("bass", "lowMid", "mid", "highMid", "treble").
   *  Returns a range between 0 (no energy/volume at that frequency) and
   *  255 (maximum energy).
   *  <em>NOTE: analyze() must be called prior to getEnergy(). analyze()
   *  tells the FFT to analyze frequency data, and getEnergy() uses
   *  the results to determine the value at a specific frequency or
   *  range of frequencies.</em></p>
   *
   *  @method  getEnergy
   *  @for p5.FFT
   *  @param  {Number|String} frequency1   Will return a value representing
   *                                energy at this frequency. Alternately,
   *                                the strings "bass", "lowMid" "mid",
   *                                "highMid", and "treble" will return
   *                                predefined frequency ranges.
   *  @param  {Number} [frequency2] If a second frequency is given,
   *                                will return average amount of
   *                                energy that exists between the
   *                                two frequencies.
   *  @return {Number}  Energy (volume/amplitude) from
   *                    0 and 255.
   *
   */
  getEnergy(frequency1, frequency2) {
    var nyquist = p5sound.audiocontext.sampleRate / 2;

    if (frequency1 === 'bass') {
      frequency1 = this.bass[0];
      frequency2 = this.bass[1];
    } else if (frequency1 === 'lowMid') {
      frequency1 = this.lowMid[0];
      frequency2 = this.lowMid[1];
    } else if (frequency1 === 'mid') {
      frequency1 = this.mid[0];
      frequency2 = this.mid[1];
    } else if (frequency1 === 'highMid') {
      frequency1 = this.highMid[0];
      frequency2 = this.highMid[1];
    } else if (frequency1 === 'treble') {
      frequency1 = this.treble[0];
      frequency2 = this.treble[1];
    }

    if (typeof frequency1 !== 'number') {
      throw 'invalid input for getEnergy()';
    }
    if (typeof frequency2 !== 'number') {
      // if only one parameter:
      var index = Math.round((frequency1 / nyquist) * this.freqDomain.length);
      return this.freqDomain[index];
    }
    if (frequency1 < 0 || frequency2 < 0) {
      throw 'invalid input for getEnergy(), frequency cannot be a negative number';
    }
    // if two parameters:
    // if second is higher than first
    if (frequency1 > frequency2) {
      var swap = frequency2;
      frequency2 = frequency1;
      frequency1 = swap;
    }
    var lowIndex = Math.round((frequency1 / nyquist) * this.freqDomain.length);
    var highIndex = Math.round((frequency2 / nyquist) * this.freqDomain.length);

    var total = 0;
    var numFrequencies = 0;
    // add up all of the values for the frequencies
    for (var i = lowIndex; i <= highIndex; i++) {
      total += this.freqDomain[i];
      numFrequencies += 1;
    }
    // divide by total number of frequencies
    var toReturn = total / numFrequencies;
    return toReturn;
  }

  // compatability with v.012, changed to getEnergy in v.0121. Will be deprecated...
  getFreq(freq1, freq2) {
    console.log('getFreq() is deprecated. Please use getEnergy() instead.');
    var x = this.getEnergy(freq1, freq2);
    return x;
  }

  /**
   *  Returns the
   *  <a href="http://en.wikipedia.org/wiki/Spectral_centroid" target="_blank">
   *  spectral centroid</a> of the input signal.
   *  <em>NOTE: analyze() must be called prior to getCentroid(). Analyze()
   *  tells the FFT to analyze frequency data, and getCentroid() uses
   *  the results determine the spectral centroid.</em></p>
   *
   *  @method  getCentroid
   *  @for p5.FFT
   *  @return {Number}   Spectral Centroid Frequency  of the spectral centroid in Hz.
   *
   *
   * @example
   *  <div><code>
   * function setup(){
   *  cnv = createCanvas(100,100);
   *  cnv.mousePressed(userStartAudio);
   *  sound = new p5.AudioIn();
   *  sound.start();
   *  fft = new p5.FFT();
   *  sound.connect(fft);
   *}
   *
   *function draw() {
   *  if (getAudioContext().state !== 'running') {
   *    background(220);
   *    text('tap here and enable mic to begin', 10, 20, width - 20);
   *    return;
   *  }
   *  let centroidplot = 0.0;
   *  let spectralCentroid = 0;
   *
   *  background(0);
   *  stroke(0,255,0);
   *  let spectrum = fft.analyze();
   *  fill(0,255,0); // spectrum is green
   *
   *  //draw the spectrum
   *  for (let i = 0; i < spectrum.length; i++){
   *    let x = map(log(i), 0, log(spectrum.length), 0, width);
   *    let h = map(spectrum[i], 0, 255, 0, height);
   *    let rectangle_width = (log(i+1)-log(i))*(width/log(spectrum.length));
   *    rect(x, height, rectangle_width, -h )
   *  }
   *  let nyquist = 22050;
   *
   *  // get the centroid
   *  spectralCentroid = fft.getCentroid();
   *
   *  // the mean_freq_index calculation is for the display.
   *  let mean_freq_index = spectralCentroid/(nyquist/spectrum.length);
   *
   *  centroidplot = map(log(mean_freq_index), 0, log(spectrum.length), 0, width);
   *
   *  stroke(255,0,0); // the line showing where the centroid is will be red
   *
   *  rect(centroidplot, 0, width / spectrum.length, height)
   *  noStroke();
   *  fill(255,255,255);  // text is white
   *  text('centroid: ', 10, 20);
   *  text(round(spectralCentroid)+' Hz', 10, 40);
   *}
   * </code></div>
   */
  getCentroid() {
    var nyquist = p5sound.audiocontext.sampleRate / 2;
    var cumulative_sum = 0;
    var centroid_normalization = 0;

    for (var i = 0; i < this.freqDomain.length; i++) {
      cumulative_sum += i * this.freqDomain[i];
      centroid_normalization += this.freqDomain[i];
    }

    var mean_freq_index = 0;

    if (centroid_normalization !== 0) {
      mean_freq_index = cumulative_sum / centroid_normalization;
    }

    var spec_centroid_freq =
      mean_freq_index * (nyquist / this.freqDomain.length);
    return spec_centroid_freq;
  }

  /**
   *  Smooth FFT analysis by averaging with the last analysis frame.
   *
   *  @method smooth
   *  @param {Number} smoothing    0.0 < smoothing < 1.0.
   *                               Defaults to 0.8.
   */
  smooth(s) {
    if (typeof s !== 'undefined') {
      this.smoothing = s;
    }
    return this.smoothing;
  }

  dispose() {
    // remove reference from soundArray
    var index = p5sound.soundArray.indexOf(this);
    p5sound.soundArray.splice(index, 1);

    if (this.analyser) {
      this.analyser.disconnect();
      delete this.analyser;
    }
  }

  /**
   *  Returns an array of average amplitude values for a given number
   *  of frequency bands split equally. N defaults to 16.
   *  <em>NOTE: analyze() must be called prior to linAverages(). Analyze()
   *  tells the FFT to analyze frequency data, and linAverages() uses
   *  the results to group them into a smaller set of averages.</em></p>
   *
   *  @method  linAverages
   *  @for p5.FFT
   *  @param  {Number}  N                Number of returned frequency groups
   *  @return {Array}   linearAverages   Array of average amplitude values for each group
   */

  linAverages(_N) {
    var N = _N || 16; // This prevents undefined, null or 0 values of N

    var spectrum = this.freqDomain;
    var spectrumLength = spectrum.length;
    var spectrumStep = Math.floor(spectrumLength / N);

    var linearAverages = new Array(N);
    // Keep a second index for the current average group and place the values accordingly
    // with only one loop in the spectrum data
    var groupIndex = 0;

    for (var specIndex = 0; specIndex < spectrumLength; specIndex++) {
      linearAverages[groupIndex] =
        linearAverages[groupIndex] !== undefined
          ? (linearAverages[groupIndex] + spectrum[specIndex]) / 2
          : spectrum[specIndex];

      // Increase the group index when the last element of the group is processed
      if (specIndex % spectrumStep === spectrumStep - 1) {
        groupIndex++;
      }
    }

    return linearAverages;
  }

  /**
   *  Returns an array of average amplitude values of the spectrum, for a given
   *  set of <a href="https://en.wikipedia.org/wiki/Octave_band" target="_blank">
   *  Octave Bands</a>
   *  <em>NOTE: analyze() must be called prior to logAverages(). Analyze()
   *  tells the FFT to analyze frequency data, and logAverages() uses
   *  the results to group them into a smaller set of averages.</em></p>
   *
   *  @method  logAverages
   *  @for p5.FFT
   *  @param  {Array}   octaveBands    Array of Octave Bands objects for grouping
   *  @return {Array}   logAverages    Array of average amplitude values for each group
   */
  logAverages(octaveBands) {
    var nyquist = p5sound.audiocontext.sampleRate / 2;
    var spectrum = this.freqDomain;
    var spectrumLength = spectrum.length;

    var logAverages = new Array(octaveBands.length);
    // Keep a second index for the current average group and place the values accordingly
    // With only one loop in the spectrum data
    var octaveIndex = 0;

    for (var specIndex = 0; specIndex < spectrumLength; specIndex++) {
      var specIndexFrequency = Math.round(
        (specIndex * nyquist) / this.freqDomain.length
      );

      // Increase the group index if the current frequency exceeds the limits of the band
      if (specIndexFrequency > octaveBands[octaveIndex].hi) {
        octaveIndex++;
      }

      logAverages[octaveIndex] =
        logAverages[octaveIndex] !== undefined
          ? (logAverages[octaveIndex] + spectrum[specIndex]) / 2
          : spectrum[specIndex];
    }

    return logAverages;
  }

  /**
   *  Calculates and Returns the 1/N
   *  <a href="https://en.wikipedia.org/wiki/Octave_band" target="_blank">Octave Bands</a>
   *  N defaults to 3 and minimum central frequency to 15.625Hz.
   *  (1/3 Octave Bands ~= 31 Frequency Bands)
   *  Setting fCtr0 to a central value of a higher octave will ignore the lower bands
   *  and produce less frequency groups.
   *
   *  @method   getOctaveBands
   *  @for p5.FFT
   *  @param  {Number}  N             Specifies the 1/N type of generated octave bands
   *  @param  {Number}  fCtr0         Minimum central frequency for the lowest band
   *  @return {Array}   octaveBands   Array of octave band objects with their bounds
   */
  getOctaveBands(_N, _fCtr0) {
    var N = _N || 3; // Default to 1/3 Octave Bands
    var fCtr0 = _fCtr0 || 15.625; // Minimum central frequency, defaults to 15.625Hz

    var octaveBands = [];
    var lastFrequencyBand = {
      lo: fCtr0 / Math.pow(2, 1 / (2 * N)),
      ctr: fCtr0,
      hi: fCtr0 * Math.pow(2, 1 / (2 * N)),
    };
    octaveBands.push(lastFrequencyBand);

    var nyquist = p5sound.audiocontext.sampleRate / 2;
    while (lastFrequencyBand.hi < nyquist) {
      var newFrequencyBand = {};
      newFrequencyBand.lo = lastFrequencyBand.hi;
      newFrequencyBand.ctr = lastFrequencyBand.ctr * Math.pow(2, 1 / N);
      newFrequencyBand.hi = newFrequencyBand.ctr * Math.pow(2, 1 / (2 * N));

      octaveBands.push(newFrequencyBand);
      lastFrequencyBand = newFrequencyBand;
    }

    return octaveBands;
  }

  _onNewInput() {
    //  disconnect FFT from sketch when something is connected
    p5sound.fftMeter.disconnect();
  }
}

// helper methods to convert type from float (dB) to int (0-255)
function freqToFloat(fft) {
  if (fft.freqDomain instanceof Float32Array === false) {
    fft.freqDomain = new Float32Array(fft.analyser.frequencyBinCount);
  }
}
function freqToInt(fft) {
  if (fft.freqDomain instanceof Uint8Array === false) {
    fft.freqDomain = new Uint8Array(fft.analyser.frequencyBinCount);
  }
}
function timeToFloat(fft) {
  if (fft.timeDomain instanceof Float32Array === false) {
    fft.timeDomain = new Float32Array(fft.analyser.frequencyBinCount);
  }
}
function timeToInt(fft) {
  if (fft.timeDomain instanceof Uint8Array === false) {
    fft.timeDomain = new Uint8Array(fft.analyser.frequencyBinCount);
  }
}

export default FFT;

```

# 📝 2026/07/30

## p5.sound とTone.js

wrapper ってなんやろか（哲学）基本的にTone.js 使用でええんか？

### LSP を加味すると。。。


```html
<script src="http://unpkg.com/tone"></script>
```

これでglobal 展開できるらしいけど（未検証）、LSP の時ATA 考慮すると、`import` 明示させた方がええか？


とはいえ、プレイグラウンドだと、別に書くから点在しちゃうか？




# 📝 2026/07/27

## [p5js4codemirror6](https://github.com/pome-ta/p5js4codemirror6/tree/18c4e92efbb0827eb968b8f0a5432b7b4cc1556f) の書き換え

↑のリンクは、このメモ時のコミット


- sandbox へは、事前に文字列HTML を作り読み込み
    - sandbox を使い回す必要がなくなったため
- いい具合に`fetch` して、取得する
    - `await` をトップレベルで使うと、`document.addEventListener('DOMContentLoaded', () => {});` が面倒になるため、要調整
- sandbox のエントリポイントが、`main.js` をroot となる？

### 非同期source 取得

```js
/* --- load Source */
async function insertFetchDoc(filePath) {
  const fetchFilePath = async (path) => {
    const res = await fetch(path);
    return await res.text();
  };
  return await fetchFilePath(filePath);
}
```

無駄ありすぎるから、そろそろなんとかしたい



# 📝 2026/07/25


## p5 のplayground

sandbox 生成時には、`.html` は差し込みが終わり完了していて欲しいかも。。。
もうp5 の再描画はせずに、ゴリっと書き直しているから。

先にsandbox を作り、js 操作で`script` を差し込んでも、`setup` の`async` のタイミングが悪い気がする。


とはいえ、`.html` ファイル要素を文字列で操作するのも少し気持ち悪い。

### sound のexample

[002-Amplitude-VisualizingLoudness](https://github.com/processing/p5.sound.js/blob/28ab3d7f6ac979f2f62086189bb6bda575fa62b0/examples/002-Amplitude-VisualizingLoudness/sketch.js#L2)

```js
async function setup() {
  sound = loadSound('https://tonejs.github.io/audio/berklee/gong_1.mp3');
  createCanvas(400, 400);
  textAlign(CENTER);
  fill(255);

  amp = new p5.Amplitude();
  sound.connect(amp);

  describe('The color of the background changes based on the amplitude of the sound.');
}
 
function mousePressed() {
  sound.play();
}
 
function draw() {
  let level = amp.getLevel();
  level = map(level, 0, 0.2, 0, 255);
  background(level, 0, 0);
  text('click to play', width/2, height/2);
}
```

`loadSound` に`await` 必要な気がしている。



# 📝 2026/07/24

以前のは、[inBox/02_stackNotes](inBox/02_stackNotes) へ移動
