# OMNeTの使い方
## 目次
- [OMNeTの使い方](#OMNeTの使い方)
    - [目次](#目次)
    - [想定環境](#想定環境)
    - [1. 基本的な使い方](#1-基本的な使い方)
        - [1.1 プロジェクトの作成・設定](#11-プロジェクトの作成設定)
        - [1.2 nedファイルについて](#12-nedファイルについて)
        - [1.3 iniファイルについて](#13-iniファイルについて)
        - [1.4 シミュレーションの実行](#14シミュレーションの実行)
        - [1.5 結果の表示](#15-結果の表示)
        - [1.6 pcapファイルの作成](#16-pcapファイルの作成)
    - [2. 基本的な制御の実装](#2-基本的な制御の実装)
        - [2.0 準備(送信端末の追加)](#20-準備)
        - [2.1 SPQの実装](#21-spqの実装)
        - [2.2 CBSの実装](#22-cbsの実装)
        - [2.3 TASの実装](#23-tasの実装)
        - [2.4 ATSの実装](#24-atsの実装)
    - [3. Pythonによる自動化](#3-pythonによる自動化)
        - [3.1 OMNeTの実行](#31-omnetの実行)
        - [3.2 結果の取得(CSV化)](#32-結果の取得csv化)
        - [3.3 ファイルの編集](#33-ファイルの編集)

## 想定環境
- OS : Ubuntu22
- OMNeT : 6.1.0
- INET : 4.5.4

## 1. 基本的な使い方

## 1.1 プロジェクトの作成・設定
### プロジェクトの作成
まずは, 新しくプロジェクトを作成する.

1. `file>new>OMNet++Project...`を選択<br>
2. `Project name`を入力<br>
3. `Next`>を押す<br>
4. `Empty project`を選択<br>
5. `Next>`を連打、Finish<br>

### モジュールの設定
OMNETには標準でTSNの機能が搭載されたモジュールが用意されており, プロジェクト内ではそれらのモジュールを使用することとなる. ここではモジュールを使用するための設定を行う.

1. 作成したプロジェクトフォルダを右クリックし, `Properties`を選択<br>
2. `Project References`から`inet4.5`にチェックを入れ, `Apply and Close`を押す<br>
3. プロジェクトフォルダで右クリックし, `Build Project`を押す<br>

## 1.2 nedファイルについて
.nedファイルは, ネットワークのトポロジーを記述するファイルである.<br>
例えば以下の簡単なネットワークを記述してみる.

![簡単なネットワークの図](images/image.png)

```
import inet.networks.base.TsnNetworkBase;
import inet.node.ethernet.Eth100M;
import inet.node.tsn.TsnSwitch;
import inet.node.tsn.TsnDevice;

network test_network extends TsnNetworkBase
{
    parameters:
        @display("bgb=530,810");
        *.eth[*].bitrate = default(100Mbps);

    submodules:
        Sender: TsnDevice {
            @display("p=380,280");
        }

        Switch: TsnSwitch {
            @display("p=300,280");
        }

        Listener: TsnDevice {
            @display("p=220,280");
        }

    connections:
        Switch.ethg++ <--> Eth100M <--> Sender.ethg++;
        Switch.ethg++ <--> Eth100M <--> Listener.ethg++;
}
```
ファイル全体はこのようになる．
以下にプログラムの詳細を解説していく.

### モジュールのimport
まずはじめに, ファイルの上部にはimport文を記述している. これは外部で定義されたモジュールを読み込むための文である. 公式に用意されたモジュールだけでなく, 自作の.nedファイルも読み込むことができる.

TSNのネットワークで使用されるモジュールは, 大抵の場合以下の通りである.
(サンプルには必要なもののみを記述している)
```
import inet.common.scenario.ScenarioManager;
import inet.linklayer.configurator.gatescheduling.contract.IGateScheduleConfigurator;
import inet.networks.base.TsnNetworkBase;
import inet.node.ethernet.EthernetLink;
import inet.node.ethernet.Eth100M;
import inet.node.tsn.TsnClock;
import inet.node.tsn.TsnDevice;
import inet.node.tsn.TsnSwitch;
```

### networkの宣言
`network [ネットワーク名]`によりネットワークを宣言する.<br>
基本的にTSNのネットワークを使用するため, `network [ネットワーク名] extends TsnNetworkBase`によりTSNのネットワークを宣言する.
```
network test_network extends TsnNetworkBase
{

}
```

### parameters
ここでは様々な設定を行う.
```
parameters:
    @display("bgb=530,810");
    *.eth[*].bitrate = default(100Mbps);
```

- `@display` : GUIでのネットワークの背景サイズや配置など, 視覚的な設定を行う.
    - `bgb=530,810` は背景ボックスのサイズを指定している.

- `*.eth[*].bitrate = default(100Mbps);`
    - すべてのノード(`*`)の`eth`インターフェイスのデフォルトのビットレートを100Mbpsに設定
    - `eth`は各デバイスにある Ethernet インターフェース名

- その他にも様々な設定が可能

### submodules
ここではネットワーク内のノード(機器)を定義する.
```
submodules:
    Sender: TsnDevice {
        @display("p=380,280");
    }

    Switch: TsnSwitch {
        @display("p=300,280");
    }

    Listener: TsnDevice {
        @display("p=220,280");
    }
```
`[機器の名前]: モジュールのタイプ {(設定)}`の形式で記述する.<br>
例に挙げたプログラムでは, 送信者(Sender), スイッチ(Switch), 受信者(Listener)を用意している.

### connections
ここではノード(機器)間の接続を定義する.
```
connections:
    Switch.ethg++ <--> Eth100M <--> Sender.ethg++;
    Switch.ethg++ <--> Eth100M <--> Listener.ethg++;
```
接続は`接続ポート1 <--> リンクタイプ <--> 接続ポート2;`の形式で記述する.<br>
#### ポートについて
- 接続するポートは`[機器の名前].[ポート]`で表す
- `++`は未使用の番号を自動で割り当てる記号であり, `Switch.ethg[0]`のように明示的に指定する手間を省いている(もちろん明示的に指定することも可能)

#### 通信について
- `<-->`は双方向通信を意味し, 片方向通信(送信のみ)の場合には`-->`が使用される(`<--`も使用可能)
- `Eth100M`は100Mbpsのイーサネット接続を表す.
- リンクタイプは自作可能
    ```
    DatarateChannel {
        datarate = 100Mbps;
        delay = 2ms;
        ber = 1e-6;
    }
    ```
    - `DatarateChannel`により定義
    - `datarate` : 通信速度
    - `delay` : 遅延
    - `ber` : ビット誤り率(Bit Error Rate)
    - その他にも様々な設定が可能

## 1.3 iniファイルについて
.iniファイルはシミュレーションを動かす際の設定を記述するファイルである.<br>
前章で作成した.nedファイルをもとにiniファイルを作成してみる.

```
[General]
network = test_network
sim-time-limit = 5s

# Senderの設定
*.Sender.numApps = 1
*.Sender.app[0].typename = "UdpBasicApp"
*.Sender.app[0].destAddresses = "Listener"
*.Sender.app[0].destPort = 1000
*.Sender.app[0].messageLength = 64B
*.Sender.app[0].sendInterval = 1s

# Listenerの設定
*.Listener.numApps = 1
*.Listener.app[0].typename = "UdpSink"
*.Listener.app[0].localPort = 1000

```
### Generalセクション
プログラムの先頭には`General`を記述する.
これは複数の設定を管理するためのものであり, `General`の他には`Config`が存在するらしいが, とりあえず記述しておけば良い.
```
[General]
```

### 全体設定
シミュレーション全体に関する設定を行う.
```
network = test_network
sim-time-limit = 5s
```

- `network` : 実行対象のネットワーク名
- `sim-time-limit` : シミュレーションを行う時間

この他にも設定項目は存在する.
- `seed-set` : 乱数のシード値 (シミュレーション内のランダム要素を排除し, 毎回同じ結果を得るために設定)
- `description` : 実行するシミュレーションの名前
- `result-dir` : 実験結果のファイル(.vec, .sca)のフォルダを指定

### 端末の設定
ネットワーク内の端末に関する設定を行う.
```
# Senderの設定
*.Sender.numApps = 1
*.Sender.app[0].typename = "UdpBasicApp"
*.Sender.app[0].destAddresses = "Listener"
*.Sender.app[0].destPort = 1000
*.Sender.app[0].messageLength = 64B
*.Sender.app[0].sendInterval = 1s

# Listenerの設定
*.Listener.numApps = 1
*.Listener.app[0].typename = "UdpSink"
*.Listener.app[0].localPort = 1000
```

- `numApps` : 動かすアプリケーションの数を設定
- `typename` : アプリケーションの種類を設定<br>
    - `UdpBasicApp` : 一定間隔でUDPパケットを送信
    - `UdpSick` : UDPパケットを受信
    - その他にも様々な設定が可能
- `localPort` : アプリケーションを動かすポートを設定

送信側端末では, 送信に関する設定も記述している.
- `destAddresses` : 送信先の端末名を設定
- `destPort` : 送信先のポート番号を設定
- `messageLength` : 送信するメッセージの長さを設定
- `sendInterval` : 送信間隔を設定

## 1.4 シミュレーションの実行
画面上部のボタン群の中に, 以下のスタートボタンが存在する. このボタンを押すことでシミュレーションのウィンドウが立ち上がる.(一番最初はシミュレーションの起動に時間がかかる.)

![シミュレーションの起動ボタン](images/image-1.png)

シミュレーションのウィンドウが立ち上がると, 画面上部のボタン群の中に以下のスタートボタンが存在する. このボタンを押すことでシミュレーションが開始する.

![alt text](images/image-2.png)

iniファイルにて設定したシミュレーションの時間が経過すると, シミュレーションの終了ダイアログが出て, 終了する.

![alt text](images/image-3.png)

## 1.5 結果の表示
シミュレーションを実行すると, その結果が.vec, .scaファイルに記録される. これらの結果は.anfファイルにて視覚的に確認可能であるため, その手順を以下に示す.

1. `プロジェクトフォルダ/result`内に存在する.vecまたは.scaファイルをクリックし, .anfファイルを作成 
2. 作成した.anfファイルを開き, 画面下部のタブから`Browse Data`へ移動
3. 画面上部の復数のフィルターなどを用いて, 見たい結果を検索
    - `result name filter`で検索するのが一番楽だと思われる
    - もちろん一覧から探してもよいが項目が多い...
4. 項目を選択することで結果のグラフが出力される
    - 出力されない場合は, 結果を取得できていない


## 1.6 pcapファイルへの記録
anfファイルだけではパケットのやり取りなど細かな情報を取得することができない．そこで，通信を`pcap`ファイルに記録し，`wireshark`などで詳細を確認する．<br>
(作成したpcapファイルをomnet上で開けばwiresharkが起動する．)

以下のコードを，[1.3節 (iniファイルについて)](#13-iniファイルについて)で作成したiniファイルに追加する．
```
# inet4.5とinet4.6で少し異なる
# inet4.5
**.crcMode = "computed"
**.fcsMode = "computed"

# inet4.6
**.checksumMode = "computed"
**.fcsMode = "computed"

# 以降は同じ
*.Sender.numPcapRecorders = 1
*.Sender.pcapRecorder[0].pcapFile = "results/Sender.pcap"

*.Listener.numPcapRecorders = 1
*.Listener.pcapRecorder[0].pcapFile = "results/Listener.pcap"
```

- `**.crcMode = "computed"` : IPやUDPなど上位層のチェックサム(CRC)をどのように扱うかを指定する．<br>
    `computed`にすると送信時に正しいチェックサムを自動計算する.

- `**.fcsMode = "computed"` : Ethernet(MAC層)のフレームチェックシーケンス(FCS)をどのように扱うかを指定する．<br>
    `computed`にすると送信フレーム末尾に正しいFCSを自動付与する．

- `.numPcapRecorders` : PcapRecorderサブモジュールの数を指定
- `.pcapRecorder[0].pcapFile` : 保存する`.pcap`のファイル名を指定

## 2. 基本的な制御の実装
## 2.0 準備
優先制御を実装するには, 少なくとも２つの送信端末が必要である. これまでに作成したネットワークの送信端末は1つであったため, ここでは2つ目の送信端末を追加し, 以下のようなネットワークを作成する.

![alt text](images/image-4.png)

### nedファイル
ネットワークの変更に伴い, nedファイルを以下のように変更した.

```
import inet.networks.base.TsnNetworkBase;
import inet.node.ethernet.Eth100M;
import inet.node.tsn.TsnSwitch;
import inet.node.tsn.TsnDevice;

network test_network extends TsnNetworkBase
{
    parameters:
        @display("bgb=530,810");
        *.eth[*].bitrate = default(100Mbps);

    submodules:
        Sender1: TsnDevice {
            @display("p=225.4,238.5");
        }

        Sender2: TsnDevice {
           @display("p=225.4,326.2");
        }

        Switch: TsnSwitch {
            @display("p=300,280");
        }

        Listener: TsnDevice {
            @display("p=397.7,280");
        }

    connections:
        Switch.ethg++ <--> Eth100M <--> Sender1.ethg++;
        Switch.ethg++ <--> Eth100M <--> Sender2.ethg++;
        Switch.ethg++ <--> Eth100M <--> Listener.ethg++;
}

```

(変更箇所詳細)
```diff
import inet.networks.base.TsnNetworkBase;
import inet.node.ethernet.Eth100M;
import inet.node.tsn.TsnSwitch;
import inet.node.tsn.TsnDevice;

network test_network extends TsnNetworkBase
{
    parameters:
        @display("bgb=530,810");
        *.eth[*].bitrate = default(100Mbps);

    submodules:
-       Sender: TsnDevice {
+       Sender1: TsnDevice {
            @display("p=225.4,238.5");
        }

+       Sender2: TsnDevice {
+           @display("p=225.4,326.2");
+       }

        Switch: TsnSwitch {
            @display("p=300,280");
        }

        Listener: TsnDevice {
            @display("p=397.7,280");
        }

    connections:
-       Switch.ethg++ <--> Eth100M <--> Sender.ethg++;
+       Switch.ethg++ <--> Eth100M <--> Sender1.ethg++;
+       Switch.ethg++ <--> Eth100M <--> Sender2.ethg++;
        Switch.ethg++ <--> Eth100M <--> Listener.ethg++;
}

```

### iniファイル
ネットワークの変更に伴い, iniファイルを以下のように変更した.<br>
`Sender*`の表記は, `Sender1`と`Sender2`に対して同じ設定をするためのものである.

```
[General]
network = test_network
sim-time-limit = 5s

# Senderの設定
*.Sender*.numApps = 1

*.Sender*.app[0].typename = "UdpBasicApp"

*.Sender*.app[0].destAddresses = "Listener"

*.Sender*.app[0].destPort = 1000

*.Sender1.app[0].messageLength = 64B
*.Sender1.app[0].sendInterval = 1s

*.Sender2.app[0].messageLength = 64B
*.Sender2.app[0].sendInterval = 1s

# Listenerの設定
*.Listener.numApps = 1
*.Listener.app[0].typename = "UdpSink"
*.Listener.app[0].localPort = 1000
```
(変更箇所詳細)
```diff
[General]
network = test_network
sim-time-limit = 5s

# Senderの設定
- *.Sender.numApps = 1
+ *.Sender*.numApps = 1

- *.Sender.app[0].typename = "UdpBasicApp"
+*.Sender*.app[0].typename = "UdpBasicApp"

- *.Sender.app[0].destAddresses = "Listener"
+ *.Sender*.app[0].destAddresses = "Listener"

- *.Sender.app[0].destPort = 1000
+ *.Sender*.app[0].destPort = 1000

- *.Sender.app[0].messageLength = 64B
- *.Sender.app[0].sendInterval = 1s

+ *.Sender1.app[0].messageLength = 64B
+ *.Sender1.app[0].sendInterval = 1s

+ *.Sender2.app[0].messageLength = 64B
+ *.Sender2.app[0].sendInterval = 1s

# Listenerの設定
*.Listener.numApps = 1
*.Listener.app[0].typename = "UdpSink"
*.Listener.app[0].localPort = 1000
```


## 2.1 SPQの実装
### SPQとは
SPQ (Strict Priority Queueing) とは, 優先度に応じたキューを用意し, 高優先度のキューから優先して送信を行う優先制御である. 最も単純な優先制御だが, 高優先度のキューにパケットが存在する限り低優先度のキューの中身は送信されないという欠点を持つ.


### 実装
iniファイルに以下の記述を追加する.

```
# SPQの実装
*.Sender*.hasOutgoingStreams = true

*.Sender1.bridging.streamIdentifier.identifier.mapping = [{stream: "video"}]
*.Sender1.bridging.streamCoder.encoder.mapping = [{stream: "video", pcp: 4}]

*.Sender2.bridging.streamIdentifier.identifier.mapping = [{stream: "best effort"}]
*.Sender2.bridging.streamCoder.encoder.mapping = [{stream: "best effort", pcp: 0}]

*.Switch.hasEgressTrafficShaping = true
*.Switch.bridging.directionReverser.reverser.excludeEncapsulationProtocols = ["ieee8021qctag"]
*.Switch.eth[*].macLayer.queue.numTrafficClasses = 2
```

送信端末の設定
- `.hasOutgoingStreams = true` : 識別子の割当を有効化
- `.bridging.streamIdentifier.identifier.mapping` : 識別子を設定
- `.bridging.streamCoder.encoder.mapping` : 識別子に基づいてPCPを設定

スイッチの設定
- `.hasEgressTrafficShaping = true` : キューをデフォルトから優先度キューに変更<br>
    実際にはスイッチ内のキューが`Ieee8021qTimeAwareShaper`に変更される. TASのゲートスケジュールを設定しなければキューの出力ゲートは常に全開放なため, SPQと同様の挙動となる.

- `.bridging.directionReverser.reverser.excludeEncapsulationProtocols = ["ieee8021qctag"]` : 通信過程でVLANタグが削除されないようにする設定

- `.macLayer.queue.numTrafficClasses = 2` : 優先度キューの数の設定<br>
    (Switch本体ではなくSwitchのインターフェイスに対して設定する点に注意)
    

### 実装の確認
ネットワーク図の`Switch > eth[2] (出力インターフェイス) > macLayer > queue`を開くと, 以下のような図が表示される.

![alt text](images/image-9.png)

この図を開いたままシミュレーションを実行すると, パケットの優先度に応じて異なるキューを通して送信が行われていることが確認できる.
![alt text](images/image-10.png)
![alt text](images/image-11.png)

### 優先度とキューの割当てについて
優先度(pcp)は0から7の8つで定義されているため，優先度キューの数も8つまで設定できる．優先度キューを8つ用意すると各優先度がそれぞれのキューに割り振られることになるが，このとき，pcp0はキュー1へ，pcp1はキュー0へと割り振られる(その他の優先度については対応する番号へ割り振られる)．<br>
このようなことが起こるのはpcp0と1の優先度の意味が反転しているためである．<br>
pcp0"best effort"は優先度を明示的に設定せずに送れるときになるべく早く送るというデフォルトのような値であるのに対し，**pcp1は"best effort"よりもさらに低優先な通信**を行うための値となっている．(pcp2以上は値の大きさに比例して優先度が高くなっている．)<br>

産業用などのネットワークではあまり使わないらしいが，車載では使うらしい(車載ネットワークの優先度の割当はIEEE 802.1DGにて定義)．

## 2.2 CBSの実装
### CBSとは
CBS (Credit-Based Shaping) とは, 各キューに「クレジット」という値を持たせ, その増減によって送信タイミングを制御する方式である.  これにより, 帯域を平準化しつつ遅延を抑え, 高・低優先度のトラフィック双方に一定の送信機会を保証することができる.

クレジットについて  
- 各キューが持つ値で, パケット送信の可否を判断する指標となる  
- クレジットが 0 以上のときのみ送信が許可される  
- パケット送信中はクレジットが減少し, 送信していない間に回復する  

idleSlope について  
- アイドル状態（送信していない時間）におけるクレジットの増加速度を表すパラメータ  
- 各キューに割り当てられた帯域幅を反映しており, 回復速度が速いほどそのキューの優先度が高い  
- トラフィック間の送信機会の公平性や帯域制御特性を決定する要素となる


### 実装
SPQを実装したiniファイルに以下の記述を追加する.

```
# CBSの実装(SPQの実装にこれを追加)
# キューの数は2つを想定
*.Switch.eth[*].macLayer.queue.transmissionSelectionAlgorithm[*].typename = "Ieee8021qCreditBasedShaper"
*.Switch.eth[*].macLayer.queue.transmissionSelectionAlgorithm[0].idleSlope = 42.68Mbps
*.Switch.eth[*].macLayer.queue.transmissionSelectionAlgorithm[1].idleSlope = 21.34Mbps
```

- `.macLayer.queue.transmissionSelectionAlgorithm[*].typename = "Ieee8021qCreditBasedShaper"` : スイッチ内のインターフェイスとキューを指定してCBSを適用<br>
    `transmissionSelectionAlgorithm[x]`の`x`でキューの番号を指定している.

- `.macLayer.queue.transmissionSelectionAlgorithm[0].idleSlope` : 指定したキューの`idleSlope`を設定<br>
    CBSの適用設定と同じく, `transmissionSelectionAlgorithm[x]`の`x`でキューの番号を指定している.

### 実装の確認
SPQと同様に, ネットワーク図の`Switch > eth[2] (出力インターフェイス) > macLayer > queue`を開くと, 以下のような図が表示される. SPQの図に`transmissionSelectAlgorithm`が追加されていれば, 適切に実装されている. 

![alt text](images/image-12.png)

また, シミュレーションを進めることで, クレジットの値に伴って`transmissionSelectionAlgorithm`が開閉していることが確認できる.

![alt text](images/image-15.png)

## 2.3 TASの実装
### TASとは
TAS (Time-Aware Shaper) とは, 送信ゲートを時間スケジュールに基づいて開閉し, トラフィック送信を制御する方式である. 決められた周期に従い, 特定の時間に特定のキューだけが送信可能となるよう制御することで, 遅延やジッタを最小限に抑え, 高精度なリアルタイム通信を実現する. 時刻同期が必要であるという欠点(利用の難しさ)を持つ.

- ジッタ : パケットが送信元から受信先に到達するまでの遅延時間が一定でなく, その時間にばらつきが生じる現象
- GCL(Gate Control List) : ゲートの開閉スケジュールを定義するリスト

### 実装
SPQを実装したiniファイルに以下の記述を追加する.

```
# TASの実装(SPQにこれを追加)
# キューの数は2つを想定
*.Switch.eth[*].macLayer.queue.transmissionGate[0].offset = 0ms
*.Switch.eth[*].macLayer.queue.transmissionGate[0].durations = [4ms, 6ms]

*.Switch.eth[*].macLayer.queue.transmissionGate[1].offset = 6ms
*.Switch.eth[*].macLayer.queue.transmissionGate[1].durations = [2ms, 8ms]
```

- `.macLayer.queue.transmissionGate[x].offset` : `x`でゲートを指定し, ゲートスケジュールの開始時間を設定<br>
    正の値のとき指定した秒数だけ開始時間が早まり, 負の値のとき指定した秒数だけ開始時間が遅くなる. 

- `.macLayer.queue.transmissionGate[x].durations` : `x`でゲートを指定し, ゲート開閉時間を設定<br>
    `[4ms, 6ms]`のような値を取り, 左はゲートの開放時間, 右はゲートの閉鎖時間を表す.

- `.macLayer.queue.transmissionGate[x].initiallyOpen = false` : `x`でゲートを指定し, ゲート閉鎖状態からサイクルを開始 (上記のコードでは使用していない)

例えば, `transmissionGate[0]`の設定(offset=0ms, durations=[4ms, 6ms])では, シミュレーション開始から4ms間ゲートが開放, 6ms間閉鎖, 4ms間開放, ... となる.<br>
また, `transmissionGate[1]`の設定(offset=6ms, durations=[2ms, 8ms])では, シミュレーション開始から4ms間ゲートが閉鎖, 2ms間ゲートが開放, 8ms間閉鎖, ...(以下2ms, 8msサイクル) となる.

#### (offset=0ms, duraitions[2ms, 8ms])と(offset=6ms, duraitions[2ms, 8ms])の図
![alt text](images/image-13.png)

### 実装の確認
SPQ, CBSと同様に, ネットワーク図の`Switch > eth[2] (出力インターフェイス) > macLayer > queue`を開くと, 以下のような図が表示される. CBSと構成は変わらないが, `transmissionGate`がシミュレーションを進めるごとに開閉(色が変化)していることが確認できる. 

![alt text](images/image-14.png)


## 2.4 ATSの実装
### ATSとは
ATS (Asynchronous Traffic Shaping) とは, 各フロー (通信単位) ごとに独立したシェーピングを行い, トラフィックを滑らかに制御する方式である. TASのように全体で共通の時間スケジュールを持たず, 各フローが個別に送信タイミングを調整することで, 非同期な通信環境でも遅延やジッタを低減できる特徴を持つ.

### 実装
**SPQ**を実装したiniファイルに以下の記述を追加する.

```
# ATSの実装(SPQの実装にこれを追加)

# ATSの処理(入力側)
*.Switch.bridging.streamCoder.decoder.mapping = [{pcp: 0, stream: "best effort"}, {pcp: 4, stream: "video"}]
*.Switch.hasIngressTrafficFiltering = true
*.Switch.bridging.streamFilter.ingress.numStreams = 2
*.Switch.bridging.streamFilter.ingress.classifier.mapping = {"best effort": 0, "video": 1}
*.Switch.bridging.streamFilter.ingress.meter[*].typename = "EligibilityTimeMeter"
*.Switch.bridging.streamFilter.ingress.meter[*].maxResidenceTime = 10ms
*.Switch.bridging.streamFilter.ingress.meter[0].committedInformationRate = 41.68Mbps
*.Switch.bridging.streamFilter.ingress.meter[0].committedBurstSize = 10 * (1000B + 28B)
*.Switch.bridging.streamFilter.ingress.meter[1].committedInformationRate = 20.84Mbps
*.Switch.bridging.streamFilter.ingress.meter[1].committedBurstSize = 5 * (1000B + 28B)

*.Switch.bridging.streamFilter.ingress.filter[*].typename = "EligibilityTimeFilter"

# ATSの処理(出力側)
# キューの数は2個を想定
*.Switch.eth[*].macLayer.queue.numTrafficClasses = 2
*.Switch.eth[*].macLayer.queue.queue[*].typename = "EligibilityTimeQueue"
*.Switch.eth[*].macLayer.queue.transmissionSelectionAlgorithm[*].typename = "Ieee8021qAsynchronousShaper"
```


#### 入力 (ingress) 側での処理の設定
ATSの特徴として, SPQのような優先度による一括制御ではなくフローごとに制御を行っていることが挙げられる. 入力データからフロー情報を読み取り振り分けているのがIngressTrafficFilteringである. 

- `.bridging.streamCoder.decoder.mapping` : スイッチにストリームを認識させる設定<br>
    これまでの制御はPCP値を利用してキューに割り振っていたが, ATSはストリーム単位で整形を行うため, 各フレームがどのようなストリームに属するかを把握する必要がある.

- `hasIngressTrafficFiltering = true` : 入力側での制御を有効化

- `.bridging.streamFilter.ingress.numStreams` : 入力側で制御するストリーム数<br>
    ここで設定された値の数だけ独立したメータ(成形器)が割り当てられる

- `.bridging.streamFilter.ingress.classifier.mapping` : ストリームとメータの対応を設定

- `.bridging.streamFilter.ingress.meter[*].typename = "EligibilityTimeMeter"` : 各ストリームに`EligibilityTimeMeter`を設定<br>
    このメータでフレームの送信可能時間(Eligibility Time)を算出し, その情報を載せたタグを付与している.(そして, 後に`EligibilityTimeQueue`により参照される.)

- `.bridging.streamFilter.ingress.meter[*].maxResidenceTime` : ATSで整形中のパケットの最大遅延時間<br>
    この時間を超えても送信可能時刻に到達しない場合は, そのフレームは破棄される.<br>
    遅延制約を守るための安全装置として機能している(らしい)

- `.bridging.streamFilter.ingress.meter[0].committedInformationRate` : ストリームが維持できる平均的なデータ転送速度<br>
    これを超えるトラヒックは抑制される.

- `.bridging.streamFilter.ingress.meter[0].committedBurstSize` : 一時的に許可される最大バースト量<br>
    `committeedInformationRate`を一瞬超えて送信可能な量.

#### 出力 (egress) 側での処理の設定
出力側ではこれまでの制御と同じようにATSの設定を行っている. 
- `.macLayer.queue.queue[*].typename = "EligibilityTimeQueue"` : キューの種類をEligibilityTimeQueueに設定<br>
    受信側の処理で付与されたEligibilityTimeTagを見て保留/送信の制御を行うキュー
- `.macLayer.queue.transmissionSelectionAlgorithm[*].typename = "Ieee8021qAsynchronousShaper"` : スイッチ内のインターフェイスとキューを指定してCBSを適用<br>

### 実装の確認
ネットワーク図の`Switch > bridging > streamFilter > ingress`を開くと, 以下のような図が表示される. ここでメーターが適切に設定されていることが確認できる. 

![alt text](images/image-16.png)

ちなみに, IngressTrafficFilteringの有効化を設定していないと, 以下のように`Switch > bridging`を開いた時点で`streamFilter`が存在しない.

![alt text](images/image-17.png)


## 3. Pythonによる自動化
## 3.1 OMNeTの実行
### 必要な情報を設定
OMNeTのパス，プロジェクト名，iniファイルのファイル名，プロジェクトのディレクトリを設定する．<br>
`project_path`の設定には`os.path.join`を使用しているが，内部では`<OMNET_PATH>/samples/<project_name>`のパスを計算している．<br>
これらの情報は後のomnetの実行に使用される．

```python
import os

# OMNeTのディレクトリを指定
OMNET_PATH = "/home/nakahara/omnetpp-6.1"
# プロジェクト名を指定
project_name = "test"
# iniファイルのファイル名を指定
ini_filename = "test.ini"

# プロジェクトのディレクトリ
project_path = os.path.join(OMNET_PATH, "samples", project_name)
```

### OMNeTの実行
`subproceess`を用いてiniファイルを実行する．命令とオプションは以下のとおりである．  
(inet4.6なら，多分4.5を4.6に修正するだけで動く)

```python
import subprocess

subprocess.run(
    [
        f'./{project_name}', 
        '-m', 
        '-n', '.:../inet4.5/examples:../inet4.5/showcases:../inet4.5/src:../inet4.5/tests/validation:../inet4.5/tests/networks:../inet4.5/tutorials', 
        '-x', 
        '--image-path=../inet4.5/images', 
        '-l', '../inet4.5/src/INET', 
        '-u', 'Cmdenv', 
        ini_filename
    ],
    cwd=project_path
)
```

- `./<project_name>` : OMNeT++のプロジェクトをビルドした実行ファイル.
- `-m` : `multirun mode`を指定．<br>
    本モードでは復数設定を順番に実行できる．(iniファイル内にConfigが復数ある場合など．)
- `-n` : NEDファイルの検索パスを指定．(`:`区切りで復数指定可能)
- `-x` : 実行後にシミュレーション結果(GUI)を自動的に開かないように設定．
- `--image-path= ` : ネットワーク構成図などに使用される画像ファイルの検索パスを指定．
- `-l` : INET Frameworkの共有ライブラリをロードする指定．
- `-u Cmdenv` : `Command Environment`を使用．(GUIではなくコンソール上で実行)
- `<ini_filename>` : シミュレーション設定ファイルを指定．

### コード全体
```python
import os
import subprocess

# OMNeTのディレクトリを指定
OMNET_PATH = "/home/nakahara/omnetpp-6.1"
# プロジェクト名を指定
project_name = "test"
# iniファイルのファイル名を指定
ini_filename = "test.ini"

# プロジェクトのディレクトリ
project_path = os.path.join(OMNET_PATH, "samples", project_name)

# 実行
subprocess.run(
    [
        f'./{project_name}', 
        '-m', 
        '-n', '.', 
        '-x', 
        '--image-path=../inet4.5/images', 
        '-l', '../inet4.5/src/INET', 
        '-u', 'Cmdenv', 
        ini_filename
    ],
    cwd=project_path
)
```

## 3.2 結果の取得(CSV化)

### 結果をCSVに保存
`subprocess`を用いて`opp_scavetool`(OMNeTの結果解析ツール)を実行する．
```python
result_path = os.path.join(project_path, "results")

subprocess.run(
    [
        'opp_scavetool', 'x', '*.sca', 
        '-f', 'name=~endToEndDelay*', 
        '-o', 'result.csv'
    ], 
    cwd=result_path
)
```
- `opp_scavetool` : OMNeTの結果解析ツール．
- `x` : `export`モード(結果をCSVなどに保存するモード)を指定．
- `*.sca` : 変換対象のファイルを指定．
- `-f` : フィルタ条件を指定．<br>
    上のサンプルコードでは，名前が`endToEndDelay`から始まるデータをフィルタリングしている．<br>
    `~`は正規表現マッチを意味する．
- `-o` : 出力ファイル名を指定．

### PythonでCSVデータを扱う
```python
import pandas as pd

df = pd.read_csv(filename)
```
pythonでCSVデータを扱うには`pandas`を用いて`DataFrame`として読み込むのが簡単である．`read_csv()`により簡単に読み込むことができる．<br>
2次元データとして扱うには`DataFrame`が良いが，それぞれのデータを1次元として扱うときには`numpy`の配列が便利．


## 3.3 ファイルの編集

### ファイルの読み込み
```python
filename = "" # 絶対パスでiniファイルなどを指定


lines = []
with open(filename, mode="r", encoding="UTF-8") as f:
    lines = f.readlines()

stripped_lines = [line.strip() for line in lines]
```

- `with open([ファイル名], mode="r") as f`ファイルを変数`f`として読み込む．<br>
    `mode="r"`は，読み込みモード．
- `readlines()` :ファイルの中身を行ごとに配列に格納する．(改行コードも行末に含まれる．)
- `strip()` : 文頭のタブや文末の改行コードなどを取り除く


### ファイルの書き込み
```python
lines = [line + "\n" for line in stripped_lines]

with open("", mode="w", encoding="UTF8") as f:
    f.writelines(lines)
```
- `with open([ファイル名], mode="w") as f`ファイルを変数`f`として読み込む．<br>
    `mode="w"`は書き込みモードで，既にファイルが存在する場合にはそれを削除して新たに書き込む．<br>
    ここでは使用していないが，追記をする場合には`mode=a`が使われる．
- `writelines()` : 配列の中身をファイルに書き込む．(改行コードをつけないと1行になってしまう点に注意．)

### 中身の書き換え
ここではパラメータ`idleSlope`を書き換えるプログラムを書いてみる．

```python
# idleSlopeの値を全て42.68Mbpsに設定する．
idleSlope = "42.68Mbps"
for i, line in enumerate(stripped_lines):
    if "idleSlope" in line:
        text_arr = line.split("=")
        stripped_lines[i] = text_arr[0] + "=" + idleSlope
```

このように，`if [word] in line`の形をとることで，`line`に指定した単語が含まれるかを調べることができる．<br>
また，`str.split()`を用いると文字列を指定した文字の前後に切り分けることができるため，ここでは`.split("=")`として`"="`の前後に切り分け，前半部分はそのまま使用し後半部分を新たな値に書き換えている．`"="`が復数あるときには配列の長さも3以上になるため，上のプログラムは`"="`が一つしか含まれないという前提がなければ動かない．<br>
もう少し条件を加えれば複雑な書き換えも可能．
