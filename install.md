# omnetのインストール

## 目次
- [OMNeTの使い方](#OMNeTの使い方)
    - [目次](#目次)
    - [想定環境](#想定環境)
    - [インストール手順](#インストール手順)
        - [omnet, inetのダウンロード](#1-omnetinetのダウンロード)
        - [パッケージのインストール](#2-パッケージのインストール)
        - [omnetの設定](#3-omnetの設定)
        - [omnetの起動](#4-omnetの起動)
        - [端末の再起動](#5-端末の再起動)
    - [その他問題解決](#その他問題解決)

## 想定環境

- Ubuntu22.のPC (Ubuntu24でも多分動く)

## インストール手順
### 1. omnet,inetのダウンロード
omnet，inetの公式ページからダウンロードする．<br>
([アーキテクチャはintelのcpuならx86_64](https://www.reddit.com/r/eclipse/comments/ydnydb/whats_the_difference_between_x86_64_and_aarch64/?tl=ja))

#### omnet
バージョン6.1.0が動作確認されていて安定
(6.2では何かがうまく行かなかった)<br>
[OMNeT++ ダウンロードページ](https://omnetpp.org/download/)<br>

#### inet
バージョン4.5.4が動作確認されていて安定<br>
[inet ダウンロードページ](https://inet.omnetpp.org/Download.html)<br>
※omnetとinetのバージョンをそろえる必要有り

#### ファイルの解凍
ダウンロードした圧縮ファイル`omnetpp-6.1.0.tgz`と`inet4.5.4.tgz`をホームディレクトリに置き, ホームディレクトリ上で下記コマンドを実行することでフォルダを展開.

```
tar xvfz omnetpp-6.1.0-linux-x86_64.tgz
```

```
tar xvfz inet-4.5.4-src.tgz
```

フォルダ名は恐らく`omnetpp-6.1`と`inet4.5`になる. 手動で展開した場合にはフォルダの階層に注意.

### 2. パッケージのインストール
#### ubuntuのアップデート
ホームディレクトリ上でubuntuのアップデートを行う．

```
sudo apt update
sudo apt dist-upgrade
sudo apt autoremove
```

#### 色々インストール
OMNET++のフォルダに移動する
```
cd omnetpp-6.1/
```
以下のコマンドにより色々インストールする
```
sudo apt-get install build-essential clang lld gdb bison flex perl python3 python3-pip libpython3-dev qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5opengl5-dev libxml2-dev zlib1g-dev doxygen graphviz libwebkit2gtk-4.1-0 xdg-utils libdw-dev
```
#### python関係のインストール
##### 仮想環境
公式ドキュメントでは仮想環境を使用しているが, 仮想環境を用いなくても正常に動作した.<br>
ただし、既にpythonを使用していた場合にはバージョンが上書きされてしまう恐れがあるため注意.
仮想環境を使用しない場合には、直接ライブラリのインストール/バージョン調整のコマンドを実行すれば良い

仮想環境を使うとバージョンの競合は防げるが，特に他のバージョンのpythonを使う機会もないためどちらでも可．  
自動化の手間を考えると仮想環境は使わないほうが楽．

`virtualenv`をインストール
```
sudo apt install python3.10-venv
```

仮想環境を作成
```
python3 -m venv .venv && source .venv/bin/activate
python3 -m pip install -r python/requirements.txt
```

仮想環境を閉じる
※今は実行しない. インストールの工程がすべて終了したら実行
```
※今は実行しない
deactivate
```
#### ライブラリのインストール/バージョンの調整
```
python3 -m pip install --user --upgrade numpy pandas matplotlib scipy seaborn posix_ipc
pip install numpy==1.26.0
pip install setuptools==75.8.2
```
#### 可視化ツール(?)のインストール
```
sudo apt-get install openscenegraph-plugin-osgearth libosgearth-dev

# もし上が実行できなければこっち
sudo apt-get install libopenscenegraph-dev
```
#### 並列処理ツール(?)のインストール
```
sudo apt-get install mpi-default-dev
```

#### パケット解析ツールのインストール
```
sudo apt-get install wireshark
```

### 3. OMNETの設定
#### 端末の設定を変更
ホームディレクトリに戻る
```
cd ..
```

`.profile`か`.zprofile`を編集して以下をファイルの一番下に追加する(nanoで開くのが楽かも)．  
これはやらなくてもいい．
これを書いておくと，ターミナルを開くと自動で`source setenv`が実行される．  
書かなかった場合は，毎回手動で実行すればよい．  
仮想環境を設定した場合は，書かないほうが都合がいいかも．  
(書くと，ターミナルを開くと常に仮想環境の中でスタートするから他の作業が若干面倒)
```
[ -f "$HOME/omnetpp-6.1/setenv" ] && source "$HOME/omnetpp-6.1/setenv"
```

OMNET++のフォルダに移動する
```
cd omnetpp-6.1
```
#### setenv
```
source setenv
```
#### configure
```
./configure
```
pkg-configのエラーが出たら以下のコードを実行する．
```
sudo apt install pkg-config
```
ccacheのエラーが出たら以下のコードを実行する.
(ccacheは無くても動くらしいが、とりあえずインストールしておく)
```
sudo apt-get install -y ccache
```
エラーが出た場合には`./configure`を実行し直す
```
./configure
```
#### make
`./cofigure`が正常に動作したら`make`を行う. <br>
※すごい時間がかかるかも
```
make
```

### 4. OMNETの起動
OMNETを起動してみる.<br>
OMNET++のフォルダ内で以下のコマンドを実行
```
omnetpp
```

### 5. 端末の再起動
最後に端末の再起動をして終了


---


## その他問題解決
### ボタンのアイコンが表示されない
GUIツールのQT系のアイコン関連に問題があると考えられる．<br>

#### 解決案1
以下のコマンドにより，QT5に含まれるプラグインを確認する．

```sh
ls /usr/lib/x86_64-linux-gnu/qt5/plugins
```

このようなフォルダが含まれているはずである．
```
audio                  imageformats           playlistformats
bearer                 mediaservice           printsupport
egldeviceintegrations  platforminputcontexts  sqldrivers
generic                platforms              xcbglintegrations
iconengines            platformthemes
```

`iconengine`の有無を確認し，以下の操作を続ける．

##### iconengineが存在している場合
`iconengine`が存在しているなら，以下のコマンドを実行する．
```
ls /usr/lib/x86_64-linux-gnu/qt5/plugins/iconengines/
```
このディレクトリに`libqsvgicon.so`が存在していなければ，[**iconengineが存在していない場合**](#iconengineが存在していない場合)の手順に従ってパッケージを再インストールする．<br>
`libqsvgicon.so`が存在しているなら，お手上げです．頑張って調べてください．

##### iconengineが存在していない場合
もし`iconengines`が存在していなければ，以下のコマンドにより`iconengines`をダウンロードする．(余計なパッケージも含まれていそうだが，とりあえず動けばいい精神であまり精査はしていない．．．)
```
sudo apt install libqt5svg5 libqt5svg5-dev qt5-style-plugins qt5-gtk-platformtheme
```

再度以下のコマンドを実行し，`iconengine`が追加されたことを確認する．
```sh
ls /usr/lib/x86_64-linux-gnu/qt5/plugins
```

#### 解決案2
`iconengine`があるにも関わらず動作しない場合には，端末で`qt5`ではなく`qt6`が優先されている可能性がある．(Ubuntu 24.04 以降では`qt6`が標準であるらしい．)

以下のコマンドにより，`qt6`のプラグインを確認する．
```
/usr/lib/x86_64-linux-gnu/qt6/plugins/
```

この中に`iconengine`が存在していることを確認．(もし存在していれば，本解決案で解決する可能性がある．)

以下のコマンドにより，明示的に`qt5`を使用するように設定．
```
export QT_PLUGIN_PATH=/usr/lib/x86_64-linux-gnu/qt5/plugins
```

この状態でOMNeTを開き，問題が解決しているのであれば`qt6`が優先されてしまっていることが問題であると考えられる．毎度
この設定をし直さなくても良いように，以下のコマンドによりホームディレクトリにある`bashrc`にコマンドを追記しておく．
```
echo 'export QT_PLUGIN_PATH=/usr/lib/x86_64-linux-gnu/qt5/plugins' >> ~/.bashrc
```

以下のコマンドにより設定を反映する．
```
source ~/.bashrc
```
