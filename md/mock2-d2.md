# 模擬試験② ドメイン2 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験②(個人学習用)。対象トピック: 2.1、2.2

## mock2-2(2.1.a 音声VLANの設定)

次の条件を満たす設定として正しいものを1つ選べ。・スイッチは PC からのデータはタグが付与されていないフレームを受信し、その PC の通信を VLAN10 に配置する。・スイッチは IP 電話からのデータは VLAN20 のタグが付与されたフレームを受信する。

- A. Switch1(config-if)#switchport mode access Switch1(config-if)#switchport access vlan 10 Switch1(config-if)#switchport voice vlan 20
- B. Switch1(config-if)#switchport mode trunk Switch1(config-if)#switchport trunk allowed vlan 10 Switch1(config-if)#switchport voice vlan 20
- C. Switch1(config-if)#switchport mode trunk Switch1(config-if)#switchport trunk native vlan 10 Switch1(config-if)#switchport trunk allowed vlan 20
- D. Switch1(config-if)#switchport mode access Switch1(config-if)#switchport voice vlan 10 Switch1(config-if)#switchport access vlan 20

**正解: A**

音声 VLAN では、音声データには VLAN タグを付加し、PC からのデータにはタグを付加せず送信することで識別を可能にしている。本問では音声データ用が VLAN20、データ用が VLAN10。IP 電話が接続するポートをアクセスポートにして VLAN を割り当て、そのポートで音声用の VLAN を指定する。B、C はトランクポートの設定のため誤り。D は音声 VLAN とデータ用 VLAN の割り当てが逆。

## mock2-39(2.1 VTP)

VTP に関する説明として正しいものを1つ選べ。

- A. トランスペアレントモードでは、VLAN 情報が VLAN データベースにのみ保存される。
- B. バージョン 2 から拡張範囲の VLAN の情報が伝播可能である。
- C. VLAN の作成を行うにはサーバモードまたはトランスペアレントモードに設定する必要がある。
- D. 作成した VLAN の情報は startup-config を削除して再起動をするとすべて初期化される。

**正解: C**

(範囲外・前提知識。VTP は v1.1 の公式トピックに含まれない。)VTP はスイッチ間で VLAN 情報を自動的に同期させる Cisco 独自のプロトコル。VLAN を作成できるのはサーバモードとトランスペアレントモードのスイッチに限られ、クライアントモードでは作成・変更できない。A: トランスペアレントモードでは vlan.dat 以外に running-config にも保存される。B: バージョン 2 では拡張 VLAN の情報は伝播されない。D: VLAN 情報は startup-config ではなく vlan.dat に保存され、startup-config の削除では初期化されない。

## mock2-56(2.2.b VLANの識別)

複数の VLAN の通信が可能なトランクリンク上で、どの VLAN の通信かを識別するスイッチの機能として正しいものを1つ選べ。

- A. ネイティブ VLAN
- B. VLAN タギング
- C. DTP
- D. VTP

**正解: B**

トランクリンクでは、IEEE 802.1Q などにより各フレームに VLAN ID を識別するタグを付加する(VLAN タギング)。受信側はタグを読み取って所属 VLAN を判別する。A はタグを付けずに送信される VLAN で識別とは無関係。C はトランクポートを動的に設定するプロトコル。D は VLAN 情報を同期するプロトコル。

## mock2-66(2.2.c ネイティブVLANの設定)

トランクリンクを通過する際、VLAN5 の通信に対してタグを付加せずに送信する場合のコマンドとして正しいものを1つ選べ。

- A. (config-if)#switchport trunk encapsulation isl
- B. (config-if)#switchport trunk native vlan 5
- C. (config-if)#switchport trunk allowed vlan 5
- D. (config-if)#switchport trunk allowed vlan add 5

**正解: B**

IEEE 802.1Q ではネイティブ VLAN に指定した VLAN の通信はタグを付けずに送信される。デフォルトの VLAN1 から変更するには switchport trunk native vlan を使う。A はトランキングプロトコルを指定するコマンド。C はトランクポートの許可 VLAN を指定するコマンド。D は許可 VLAN を追加するコマンド。

## mock2-10(2.5.c PortFast が迂回するステータス)

PortFast の設定を行った場合、どのポートのステータスを迂回するか。正しいものを2つ選べ。

- A. ディセーブル
- B. ブロッキング
- C. リスニング
- D. ラーニング
- E. フォワーディング

**正解: C、D**

ポートステータスは、ディセーブル(無効)、ブロッキング(BPDU 受信のみ。初期状態や非指定ポート)、リスニング(BPDU を送受信して役割を決定。学習も転送もしない)、ラーニング(MAC アドレスを学習。転送はしない)、フォワーディング(学習も転送も行う)の5つ。PortFast を設定すると、リスニングとラーニングを経由せずにフォワーディング状態になり、通信が可能になる。

## mock2-21(2.5.a PVST+ のブリッジ ID)

PVST+ におけるブリッジ ID に関する説明として正しいものを2つ選べ。

- A. ブリッジプライオリティは 4 ビットのブリッジプライオリティと 12 ビットの拡張システム ID で構成されている。
- B. MAC アドレスがブリッジプライオリティより優先される。
- C. ブリッジプライオリティのデフォルトは 4096 である。
- D. ブリッジプライオリティは 4096 の倍数が設定可能である。
- E. ブリッジ ID はブロードキャストで送信される。

**正解: A、D**

PVST+ では VLAN ごとにブリッジ ID を区別するため、2 バイトのブリッジプライオリティが 4 ビットのプライオリティと 12 ビットの拡張システム ID(VLAN 番号)に分けられる。B: ブリッジプライオリティが MAC アドレスより優先される。C: デフォルトは 32768。E: ブリッジ ID はマルチキャストアドレスで送信される。

## mock2-30(2.5.b 最良の BPDU を受信したポート)

STP において最良の BPDU を受信したポートはどのポートか。正しいものを1つ選べ。

- A. ルートブリッジ
- B. ルートポート
- C. 指定ポート
- D. 非指定ポート

**正解: B**

最良の BPDU(パスコストの累計が最も小さい BPDU)を受信したポートがルートポートになる。ルートポートは各スイッチに1つだけで、ルートブリッジへの最短経路となる。A: ルートブリッジはスイッチの役割でポート名ではない。C: 指定ポートは BPDU を送信する側。D: 最良ではない BPDU を受信するポートが非指定ポートとなりブロックされる。

## mock2-44(2.5.a ルートブリッジを保証するコマンド)

PVST+ において、スイッチが常にルートブリッジであることを保証するコマンドとして正しいものを1つ選べ。

- A. (config)#spanning-tree vlan 10 priority 0
- B. (config)#spanning-tree vlan 10 root primary
- C. (config)#spanning-tree mode rapid-pvst
- D. (config)#spanning-tree mode pvst

**正解: A**

ルートブリッジにしたいスイッチは他より小さいブリッジプライオリティにする。0 を含む 4096 の倍数を指定でき、最小値は 0。B: 自身がルートブリッジになるよう値を設定するが、すでにプライオリティ 0 のスイッチがあるとそれ以下にできず、ルートになるとは限らない。C: RSTP への動作モード変更。D: STP への動作モード変更。

## mock2-73(2.4 他ベンダーと接続する EtherChannel のプロトコル)

スイッチ上において帯域の向上と耐障害性の向上のために、4 つのポートを 1 つにバンドルし、Cisco 製以外の他ベンダーのスイッチと接続する。関連するプロトコルとして正しいものを1つ選べ。

- A. PAgP
- B. LACP
- C. CDP
- D. LLDP

**正解: B**

ポートのバンドルは EtherChannel。他ベンダーとは標準化された LACP を使う。LACP の active / passive モードでは、両側を passive にすると EtherChannel を形成できない。A: PAgP は Cisco 独自。C、D: 隣接機器の情報を取得するプロトコル。

## mock2-78(2.4 port-channel min-links)

現在 4 本のリンクで LACP を使用して EtherChannel を形成している。このとき、障害によりリンクが 1 本だけになった場合に EtherChannel を無効化し、自動的に Port-Channel インターフェイスをシャットダウンさせるには、どのコマンドを実行すればよいか。正しいものを1つ選べ。

- A. Switch1(config)#interface Port-channel 1 Switch1(config-if)#port-channel min-links 1
- B. Switch1(config)#interface Port-channel 1 Switch1(config-if)#port-channel min-links 2
- C. Switch1(config)#interface Port-channel 1 Switch1(config-if)#port-channel min-links 3
- D. Switch1(config)#interface Port-channel 1 Switch1(config-if)#port-channel min-links 4

**正解: B**

port-channel min-links は、使用可能なリンクが指定数を下回ると Port-channel インターフェイスを自動的にシャットダウンする。1本だけになったときに停止させたいので、2本以上を条件とする min-links 2 を設定する。

## mock2-84(2.5.c 即座に通信可能になる機能)

RSTP を設定した状態で、ポートがアップすると即座に通信可能な状態となる機能はどれか。正しいものを1つ選べ。

- A. PortFast
- B. BPDU ガード
- C. ルートガード
- D. PVST

**正解: A**

PortFast を設定すると、リスニング、ラーニングを経由せず即座にフォワーディング状態へ移行する。PC などの端末が接続されたポートで、アップと同時に通信が可能になる。

## mock2-9(2.8 WLC への接続と中間者攻撃)

ワイヤレス LAN コントローラへの接続方法のうち、中間者攻撃の被害にあうリスクがある接続方法はどれか。正しいものを1つ選べ。

- A. コンソール
- B. HTTPS
- C. TELNET
- D. SSH

**正解: C**

TELNET は暗号化機能を持たず平文で送信されるため、ユーザ名・パスワード・操作内容が盗聴される危険性が高い。WLC ではデフォルトで TELNET 接続は無効化されている。

## mock2-27(2.9 WPA2 エンタープライズの GUI 設定)

ワイヤレス LAN コントローラの GUI でセキュリティ設定を行う。最も強度の高い暗号アルゴリズムを使用して WPA2 エンタープライズを実装する方法として正しいものを3つ選べ。

- A. 「Layer 2 Security」の項目で WPA+WPA2 を選択する。
- B. 「Layer 2 Security」の項目で 802.1X を選択する。
- C. 「WPA2 Encryption」の項目で TKIP を選択する。
- D. 「WPA2 Encryption」の項目で AES を選択する。
- E. 「Authentication Key Management」の項目で 802.1X を選択する。
- F. 「Authentication Key Management」の項目で PSK を選択する。

**正解: A、D、E**

Security > Layer 2 タブで、Layer 2 Security は WPA+WPA2、WPA2 Encryption は AES、Authentication Key Management は 802.1X を選ぶ。

## mock2-38(2.9 WLAN 新規作成時の入力値)

ワイヤレス LAN コントローラの GUI で新しい WLAN を作成する際に、入力に必要となる値を2つ選べ。

- A. ASCII
- B. SSID
- C. HEX
- D. Profile Name
- E. VLAN Id

**正解: B、D**

新規に WLAN を作成する際は、はじめに SSID と Profile Name を指定する。

## mock2-48(2.6 WLC が管理する AP の種類)

ワイヤレス LAN コントローラによって管理されるアクセスポイントの種類として正しいものを1つ選べ。

- A. 自律型
- B. 集中管理型
- C. ブリッジ
- D. ローカル

**正解: B**

自律型は単独で動作し個別に管理・設定する。集中管理型(Lightweight アクセスポイントとも呼ぶ)は WLC を介して一括で管理・設定する。

## mock2-71(2.9 5GHz 帯を優先する機能)

2.4GHz 帯と 5GHz 帯の両周波数の規格に対応している環境において、5GHz 帯に優先的に接続する機能の名称として正しいものを1つ選べ。

- A. IEEE 802.11r
- B. デュアルバンド
- C. バンドセレクト
- D. Fast Transition

**正解: C**

バンドセレクト(Band Select)を有効化すると、デュアルバンド環境で 5GHz 帯が優先的に使用される。WLC の Advanced タブで設定する。

## mock2-74(2.7 アウトオブバンド管理のポート)

ワイヤレス LAN コントローラのポートのうち、アウトオブバンド管理を行うポートとして正しいものを2つ選べ。

- A. ディストリビューションシステムポート
- B. サービスポート
- C. コンソールポート
- D. 冗長ポート

**正解: B、C**

アウトオブバンド管理は、データ通信経路とは独立した経路で機器を管理する方式で、主に障害発生時や初期設定時に使う。サービスポートとコンソールポートが該当する。

## mock2-93(2.6 WLC の機能)

ワイヤレス LAN コントローラの機能として正しいものを3つ選べ。

- A. ビーコンの送信
- B. ワイヤレス LAN クライアントの認証
- C. アクセスポイント間での干渉の管理
- D. データの暗号化および復号
- E. 使用するセキュリティ規格の決定

**正解: B、C、E**

スプリット MAC アーキテクチャでは、AP が電波の送受信、データの暗号化と復号、ビーコンやプローブ応答などを担当し、WLC がセキュリティポリシー、認証、ローミング管理、モビリティ管理などを担当する。WLC は DCA(Dynamic Channel Assignment)でチャネルの割り当ても行う。A、D は AP の機能。

## mock2-6(2.3 CDP の無効化と隣接情報の表示)

以下の図を参照してください。 次の条件を満たすように Router2 を設定する場合のコマンドとして正しいもの を 1 つ選択してください。 ・Router2 の Gi0/1 では隣接機器の検出を有効化する。 ・Router2 の Gi0/0 では隣接機器の検出を無効化する。 ・Router2 で Router1 の Gi0/0 の IP アドレス情報を表示する。 ・Router1、Router2 ともに Cisco 独自の隣接機器の検出プロトコルを使用する。

![図](figs/mock2-q06.png)

- A. Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#no lldp transmit Router2(config-if)#no lldp receive Router2(config-if)#end Router2#show lldp neighbors detail
- B. Router2(config)#lldp run Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#no lldp transmit Router2(config-if)#no lldp receive Router2(config-if)#end Router2#show lldp neighbors
- C. Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#no cdp enable Router2(config-if)#end Router2#show cdp neighbors
- D. Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#no cdp enable Router2(config-if)#end Router2#show cdp neighbors detail

**正解: D**

第 12 章 CDP・LLDP の問題です。Cisco 機器では CDP はデフォルトで有効に なっているため、有効化のコマンドを実行する必要はありません。ただし、全インター フェイスで有効となっているため、Router2 の Gi0/0 では no cdp enable コマンドを実 行して CDP を無効化します。隣接機器から受信した情報を確認するには、show cdp neighbors や show cdp neighbors detail コマンドがありますが、隣接機器の IP アド レスを表示することができるのはより詳細な情報を表示する show cdp neighbors detail コマンドとなります。 よって、D が正解となります。

## mock2-18(2.4 LACP のモードの組み合わせ)

以下の図を参照してください。 Switch1#show running-config | interface GigabitEthernet 0/1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100, 200, 300 channel-group 1 mode on Switch1#show running-config | interface GigabitEthernet 0/2 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100, 200, 300 channel-group 1 mode on Switch2#show running-config | interface GigabitEthernet 0/1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100, 200, 300 channel-group 1 mode active Switch2#show running-config | interface GigabitEthernet 0/2 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100, 200, 300 channel-group 1 mode active Switch1とSwitch2で上記のコマンドを設定しましたが、LACPのEtherChannel が形成できません。正しく形成するための変更として正しいものを1つ選べ。

![図](figs/mock2-q18.png)

- A. トランキングプロトコルを ISL に変更する。
- B. ポートをアクセスポートに変更する。
- C. Switch1 の EtherChannel のモードを active または passive に変更する。
- D. Switch2 の EtherChannel のモードを on に変更する。

**正解: C**

第 9 章 EtherChannel の問題です。LACP のモードには active と passive があ ります。Switch1 ではモードを on に設定していることから、プロトコルを使用しない手 動での設定になっていることがわかります。そのため、Switch1 のモードを LACP の active または passive に変更します。 A. トランキングプロトコルは、IEEE 802.1Q でも ISL でもバンドルを形成するポー トで一致していれば問題なく EtherChannel が形成できるため誤りです。 B. EtherChannel は、アクセスポートでもトランクポートでも問題なく形成できるた め誤りです。 D. Switch2 のポートチャネルを on に変更した場合、手動の EtherChannel が形成さ れるため誤りです。 よって、C が正解となります。

## mock2-36(2.4 LACP バンドルへの追加)

以下の図を参照してください。 Switch1#show etherchannel summary （省略) Group Port-channel Protocol Ports ------+-------------+-----------+--------------------------------- 10 Po10(RU) LACP Gi0/1(P) Gi0/2(P) 上記の EtherChannel の構成となっているスイッチに、新たに Gi0/3 をバンド ルに追加する必要があります。正しいコマンドを 1 つ選択してください。

![図](figs/mock2-q36.png)

- A. Switch1(config)#interface GigabitEthernet 0/3 Switch1(config-if)#no switchport Switch1(config-if)#channel-group 10 mode active
- B. Switch1(config)#interface GigabitEthernet 0/3 Switch1(config-if)#switchport trunk encapsulation dot1q Switch1(config-if)#switchport mode trunk Switch1(config-if)#channel-group 10 mode on
- C. Switch1(config)#interface GigabitEthernet 0/3 Switch1(config-if)#switchport trunk encapsulation dot1q Switch1(config-if)#switchport mode trunk Switch1(config-if)#channel-group 10 mode active
- D. Switch1(config)#interface GigabitEthernet 0/3 Switch1(config-if)#no switchport Switch1(config-if)#channel-group 1 mode active

**正解: A**

第 9 章 EtherChannel の 問 題 で す。 表 示 結 果「Po10（RU） 」 か ら、 レ イ ヤ 3EtherChannel が形成されていることがわかります。また、使用しているプロトコルは LACP、グループ番号は 10 であることも確認できます。バンドルを形成するポートでは これらの条件をそろえて設定する必要があります。 B. レイヤ 2 のスイッチポートで EtherChannel を形成し、LACP を使用せずに手動で 設定しているため誤りです。 C. レイヤ 2 のスイッチポートで EtherChannel を形成しているため誤りです。 D. グループ番号を 1 で設定しているため誤りです。 よって、A が正解となります。

## mock2-58(2.3 CDP 隣接情報の表示コマンド)

以下の図を参照してください。 Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone, D - Remote, C - CVTA, M - Two-port Mac Relay Device ID Local Intrfce Holdtme Capability Platform Port ID Router1 Gig 0/1 146 R S I CISCO1921 Gig 0/0 上記の結果を出力するコマンドとして正しいものを 1 つ選択してください。

![図](figs/mock2-q58.png)

- A. #show cdp neighbors
- B. #show ip interface brief
- C. #show lldp neighbors detail
- D. #show ip route

**正解: A**

第 12 章 CDP・LLDP の問題です。本問の結果を出力するコマンドは show cdp neighbors です。show cdp neighbors コマンドでは、CDP によって収集した隣接機器 の要約情報を表示することができます。詳細情報を確認するには show cdp neighbors detail を実行します。 よって、A が正解となります。

## mock2-59(2.1 サブインターフェイスの追加)

以下の図を参照してください。 Router1#show running-config （省略） ! interface GigabitEthernet0/1 no ip address duplex auto speed auto ! interface GigabitEthernet0/1.10 encapsulation dot1q 10 ip address 192.168.10.254 255.255.255.0 ! Router1 で上記のコマンドを設定しましたが、PC 同士で通信ができません。通 信ができるようにするには、以下のどの設定を行えばよいでしょうか。正しいも のを 1 つ選択してください。なお、スイッチと PC の設定は正しく行われている ものとします。

![図](figs/mock2-q59.png)

- A. Router1(config)#interface GigabitEthernet 0/1 Router1(config-if)#ip address 192.168.20.254 255.255.255.0
- B. Router1(config)#interface GigabitEthernet 0/1.10 Router1(config-if)#ip address 192.168.20.254 255.255.255.0
- C. Router1(config)#interface GigabitEthernet 0/1.20 Router1(config-subif)#encapslation dot1q 20 Router1(config-subif)#ip address 192.168.20.254 255.255.255.0
- D. Router1(config)#interface GigabitEthernet 0/1.20 Router1(config-subif)#encapslation dot1q 20 native Router1(config-subif)#ip address 192.168.20.254 255.255.255.0

**正解: C**

第 7 章 VLAN 間ルーティングの問題です。ルータオンアスティックの構成で VLAN 間ルーティングの設定を行うには、ルータの物理インターフェイスにサブインター フェイスを作成する必要があります。サブインターフェイスを作成するには、グローバル コンフィギュレーションモードで interface ＜インターフェイス＞ . ＜論理番号＞コマン ドを実行します。本問の場合、インターフェイスは 0/1、論理番号は任意となります。 ルータでトランキングプロトコルを指定する場合には、サブインターフェイスコンフィ ギュレーションモードで encapsulation ＜ dot1q ¦ isl ＞ ＜ VLAN 番号＞コマンドを実 行します。使用するトランキングプロトコルは接続するスイッチと合わせる必要がありま すが、図より dot1q が使用されていると推測します。本問の場合、トランキングプロトコ ルは dot1q、VLAN 番号は 20 となります。このコマンドを入力後、IP アドレスの設定を 行います。 A. ルータの物理インターフェイスに IP アドレスを設定する必要はないため誤りです。 B. すでに設定済みのサブインターフェイス Gi0/1.10 に IP アドレスを上書きしている ため誤りです。 D. native オプションはネイティブ VLAN 用のサブインターフェイス作成の際に用いま す。図から VLAN20 はネイティブ VLAN ではないため誤りです。 よって、C が正解となります。
