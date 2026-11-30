# 模擬試験① ドメイン2 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験①(個人学習用)。対象トピック: 2.4、2.5

## mock1-2(2.5 PVST+)

PVST+ に関する説明として正しいものを2つ選べ。

- A. 各 VLAN で共通の STP インスタンスを使用する。
- B. VLAN ごとに異なる STP インスタンスを使用する。
- C. VLAN によっては通信の効率が悪くなってしまう場合がある。
- D. VLAN ごとに通信の効率を最適化することができる。

**正解: B、D**

PVST+ では STP のツリー構成を VLAN ごとに考える。各 VLAN で最適と思われるスイッチをルートブリッジにでき、ポートの役割を調整することで、それぞれの VLAN で効率の良いルートを通過できる。A、C は CST に関する説明である。CST はすべての VLAN を1つの共通した STP インスタンスとして管理するため、ルートブリッジの位置が VLAN によらず一箇所になり、VLAN によっては効率の悪いルートを通過することになる。

## mock1-30(2.5.a ルートポートの選出基準)

ルートポートの選出基準において最初に使用される基準はどれか。正しいものを1つ選べ。

- A. パスコストの累計値
- B. 送信元ブリッジ ID
- C. 送信元ポート ID
- D. MAC アドレス

**正解: A**

ルートポートは次の3つの基準によって選出される。①累計のパスコストが最も小さいポート ②送信元ブリッジ ID が最も小さい BPDU を受け取ったポート ③送信元ポート ID が最も小さい BPDU を受け取ったポート。

## mock1-45(2.4 レイヤ3 EtherChannel)

スイッチで2つのポートを1つにバンドルし、レイヤ3 EtherChannel の設定を行おうとしている。レイヤ3 EtherChannel における IP アドレスの設定について正しく述べられているものを1つ選べ。

- A. 4 つのポートすべてに IP アドレスを設定する。
- B. 任意の 1 つのポートに IP アドレスを設定する。
- C. ポートチャネルインターフェイスに IP アドレスを設定する。
- D. 管理インターフェイスに IP アドレスを設定する。

**正解: C**

レイヤ3 EtherChannel の設定は基本的にレイヤ2 EtherChannel と同じだが、IP アドレスの設定はバンドルされた Port-channel インターフェイスで行う必要がある。A、B は、個々の物理ポート上では IP アドレスの設定は行わないため誤り。D の管理インターフェイスとは管理 VLAN 用のインターフェイスであり、EtherChannel とは無関係のため誤り。

## mock1-71(2.5.b STP のポートステータス)

STP のポートのステータスにおいて、MAC アドレスを学習するがフレームを転送しない状態として正しいものを1つ選べ。

- A. ディセーブル
- B. ブロッキング
- C. リスニング
- D. ラーニング
- E. フォワーディング

**正解: D**

| ポートのステータス | 意味 | MAC アドレス学習 | フレーム転送 |
|---|---|---|---|
| ディセーブル (Disabled) | シャットダウンされていたり、障害が発生して無効となっている状態 | しない | しない |
| ブロッキング (Blocking) | BPDU を受信するが、データフレームを転送しない状態。初期や非指定ポートはこの状態になる | しない | しない |
| リスニング (Listening) | BPDU を送受信し、各ポートの役割決定を行っている状態 | しない | しない |
| ラーニング (Learning) | BPDU を送受信し、MAC アドレステーブルを学習している状態 | する | しない |
| フォワーディング (Forwarding) | データの転送が可能な状態。ルートポート、指定ポートは最終的にこの状態になる | する | する |

## mock1-86(2.5.c PortFast)

spanning-tree portfast コマンドに関する説明として正しく述べられているものを1つ選べ。

- A. BPDU の送受信を停止する。
- B. 特定のポートのコンバージェンスを短縮する。
- C. すべてのポートのコンバージェンスを短縮する。
- D. ポートを即座にラーニング状態にする。

**正解: B**

PortFast を設定すると、そのポートは通常の STP の状態遷移を経由せずにすぐにフォワーディング状態になり、通信が可能になる。コンバージェンスまでの時間を短縮できる。A は、PortFast を設定しても BPDU の送受信は停止しない(停止する機能は BPDU フィルタリング)ため誤り。C は、コマンドがインターフェイスモードで実行され、指定したポートでのみ有効になるため誤り。D は、リスニングとラーニングを経由せずにフォワーディングとなるため誤り。

## mock1-44(2.9 WLC の QoS レベル)

Voice over Wireless LAN を設定する際に、ワイヤレス LAN コントローラの GUI で選択する QoS レベルとして適切なものを1つ選べ。

- A. Platinum
- B. Gold
- C. Silver
- D. Bronze

**正解: A**

QoS レベル: Platinum(voice)は Voice over Wireless LAN 用の高品質のサービス。Gold(video)は高品質のビデオアプリケーション用。Silver(best effort)はクライアント用の通常の帯域幅で、デフォルトの設定。Bronze(background)はゲストサービス用の最小の帯域幅。

## mock1-65(2.6 WLC のチャネル割り当て)

ワイヤレス LAN コントローラは、各アクセスポイントに対してどのようにチャネルを割り当てていくか。正しく述べられているものを1つ選べ。

- A. 電波強度、ノイズ、他のアクセスポイントとの干渉などを解析して重複のないチャネルを動的に割り当てる。
- B. 隣接するアクセスポイント間で 2.4GHz 帯と 5GHz 帯を使い分けて重複のないチャネルを動的に割り当てる。
- C. 異なるベンダーのアクセスポイント間で重複のないチャネルを動的に割り当てる。
- D. 機種の異なるアクセスポイント間で重複のないチャネルを動的に割り当てる。

**正解: A**

WLC は送信電力の調整やチャネルの割り当てを自動で行い、電波環境を最適化する。チャネルの割り当て機能を DCA(Dynamic Channel Assignment)と呼び、電波強度、ノイズ、他のアクセスポイントとの干渉、利用率などを解析して最適なチャネルを割り当てる。

## mock1-72(2.9 SSID の特徴)

SSID(ESSID)の特徴について正しく述べられているものを3つ選べ。

- A. ワイヤレス LAN 内の速度を制御する。
- B. 最大 32 文字の英数字を使用する。
- C. 通常はアクセスポイントの MAC アドレスが使用される。
- D. 認証や暗号化といったセキュリティ機能を提供する。
- E. 非表示にすることやブロードキャストすることができる。
- F. 大文字と小文字が区別される。

**正解: B、E、F**

SSID(ESSID)は ESS を識別する ID。最大 32 文字の英数字や記号が使え、大文字と小文字は区別される。通常はビーコンでブロードキャストされるが、無効にして非表示にもできる(ステルスモード)。A: 速度はワイヤレス規格などで決まる。C: BSSID の説明。D: セキュリティ規格は SSID と紐づくが、SSID 自体がセキュリティ機能を提供するわけではない。

## mock1-97(2.9 管理フレーム保護と Comeback timer)

不正なクライアントからのアクセスポイントへの DoS 攻撃を緩和するために、不正なアソシエーション要求が連続してやってくる際にその要求を再度受け付けるまで 5 秒待機する設定を行う。ワイヤレス LAN コントローラの GUI で設定する内容として正しいものを2つ選べ。

- A. PMF 機能を有効化する。
- B. IEEE 802.1X 認証を有効化する。
- C. MAC フィルタリングを有効化する。
- D. Comeback timer を 5 に設定する。
- E. SA Query Timeout を 5 に設定する。

**正解: A、D**

管理フレームを保護する PMF(Protected Management Frames)を有効化すると、管理フレームの偽装による DoS 攻撃などを軽減できる。Comeback timer では、アソシエーション要求が拒否されたクライアントが再度要求を送れるまで待機する時間を指定できる。

## mock1-99(2.7 WLC に LAG を実装する目的)

ワイヤレス LAN コントローラに LAG を実装する目的について正しく述べられているものを1つ選べ。

- A. 高速なローミングを実現するため。
- B. リンクの冗長性・負荷分散・帯域の向上を実現するため。
- C. 管理フレームを保護するため。
- D. ワイヤレス LAN コントローラとの接続が失われた後も通信を継続させるため。

**正解: B**

LAG(Link Aggregation)でディストリビューションシステムポートを複数バンドルし、帯域幅の向上・負荷分散を実現する。1つ以上のポートが動作していれば通信を継続できるため、冗長構成としても機能する。A: IEEE 802.11r の説明。C: PMF の説明。D: アクセスポイントの FlexConnect モードの説明。

## mock1-80(2.3 CDP で取得できる情報)

Cisco Discovery Protocol を使用して取得できる情報として正しいものを3つ選べ。

- A. ホスト名
- B. トランキングプロトコル
- C. ネイティブ VLAN
- D. IP アドレス
- E. OSPF プライオリティ

**正解: A、C、D**

CDP で収集できる情報: 隣接機器のデバイス名、ネットワーク層のアドレス、プラットフォーム、機能(スイッチかルータかなど)、自身が受信したインターフェイス、隣接機器の接続インターフェイス、保持時間、IOS バージョン、CDP バージョン、VTP ドメイン名、ネイティブ VLAN、全二重・半二重。VTP ドメイン名・ネイティブ VLAN・全二重/半二重は CDP バージョン 2 でなければ確認できない。B と E は収集可能な情報に含まれない。

## mock1-93(2.2.a DTP の動作モード)

2 台のスイッチ間でトランクリンクを形成しようとしている。対向のスイッチが dynamic desirable モードまたは dynamic auto モードに設定されている場合に、自身のスイッチに設定すべきモードとして正しいものを2つ選べ。

- A. trunk
- B. access
- C. dynamic desirable
- D. dynamic auto

**正解: A、C**

trunk または dynamic desirable に設定すれば、対向が dynamic desirable でも dynamic auto でもトランクになる。B: access に設定すると必ずアクセスポートになる。D: dynamic auto 同士はアクセスポートとして動作する。

## mock1-9(2.4 EtherChannelの許可VLAN不一致)

以下の図を参照してください。 Switch1#show running-config ! interface Port-channel1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200 ! interface GigabitEthernet0/1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200,300 channel-group 1 mode active ! interface GigabitEthernet0/2 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200 channel-group 1 mode active Switch2#show running-config ! interface Port-channel1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200,300 ! interface GigabitEthernet0/1 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200,300 channel-group 1 mode active interface GigabitEthernet0/2 switchport trunk encapsulation dot1q switchport mode trunk switchport trunk allowed vlan 100,200,300 channel-group 1 mode active Switch1 と Switch2 で上記のコマンドを設定し、LACP を使用したレイヤ 2EtherChannel を形成しましたが、一部のリンクが正しく形成できていません でした。正しく設定するための変更として正しいものを 1 つ選択してください。

![図](figs/mock1-q09.png)

- A. Switch1 の Po1 に対して、「switchport trunk allowd vlan 300」 を実行する。
- B. Switch1 の Po1 に対して、「switchport trunk allowd vlan add 300」 を実行する。
- C. Switch1 の Gi0/2 に対して、「switchport trunk allowd vlan 300」 を実行する。
- D. Switch1 の Gi0/2 に対して、 「switchport trunk allowd vlan add 300」 を実行する。

**正解: B**

第 9 章 EtherChannel の問題です。EtherChannel で複数のポートをバンドルす る場合、様々な条件を合わせておく必要があります。その条件の中の一つに、許可 VLAN の設定があります。表示結果を確認すると、Switch1 では Po1 の設定と物理インター フェイスの設定にずれがあり、正常にバンドルできていないことがわかります。対向の Switch2 との整合性を考慮すると、VLAN100、200、300 を許可する設定にすべきな ので、Switch1 の Po1 に追加で VLAN300 を許可する設定を行います。EtherChannel の設定を変更する際は、作成された Port-channel インターフェイスの設定を変更すれ ば、バンドルされている個々の物理インターフェイスにもその変更が適用されます。 よって、B が正解となります。

## mock1-18(2.2 トランク許可VLANの追加)

以下の図を参照してください。 許可 VLAN に VLAN30 を追加する場合のコマンドとして正しいものを 2つ選べ。なお、既に許可されている VLAN については引き続き許可するも のとします。

![図](figs/mock1-q18.png)

- A. (config-if)#switchport trunk allowed vlan 1,10,20,30
- B. (config-if)#switchport trunk allowed vlan 30
- C. (config-if)#switchport trunk allowed vlan add 30
- D. (config-if)#switchport trunk allowed vlan all

**正解: A、C**

第 7 章 VLAN の問題です。switchport trunk allowed vlan コマンドはトランク ポートで許可する VLAN を変更するコマンドです。現在の VLAN1、10、20 が許可され て い る 状 態 か ら VLAN30 を 追 加 で 許 可 す る に は、switchport trunk allowed vlan 1,10,20,30 コ マ ン ド を 実 行 し て 許 可 VLAN を す べ て 列 挙 す る 方 法 や、switchport trunk allowed vlan add 30 コマンドを実行して既存の許可 VLAN である 1、10、20 に 30 を追加する方法などがあります。 B. switchport trunk allowed vlan 30 コマンドを実行すると許可 VLAN は 30 だけ になるため誤りです。 D. switchport trunk vlan add all コマンドは、トランクポートですべての VLAN を 許可するコマンドです。現在作成されている VLAN1、10、20、30、40 が許可される ため誤りです。 よって、A、C が正解となります。

## mock1-21(2.1 音声VLANの動作)

以下の図を参照してください。 Switch1#show running-config （省略） ! interface GigabitEthernet0/1 switchport mode access switchport voice vlan 10 ! Switch1 には上記の設定がされています。Switch1 の Gi0/1 に IP 電話、IP 電 話のさらに先に PC が接続されている際の動作として正しく述べられているもの を 1 つ選択してください。

![図](figs/mock1-q21.png)

- A. PC のデータと音声データは VLAN10 を通じて送受信が行われる。
- B. PC のデータは VLAN10 を通じて、音声データは VLAN1 を通じて送受信 が行われる。
- C. PC のデータは VLAN1 を通じて、音声データは VLAN10 を通じて送受信 が行われる。
- D. PC のデータには VLAN10 というタグをつけ、音声データには VLAN タグ をつけずに送受信が行われる。

**正解: C**

第 7 章音声 VLAN の問題です。データ用の VLAN と音声用の VLAN を用意し、ス イッチに接続された IP 電話に音声用の VLAN を割り当てることで、音声トラフィックと データトラフィックを分離し、音声通信を優先的に転送できるようにする機能を音声 VLAN といいます。表示結果より音声用の VLAN は VLAN10 が、データ用の VLAN は表 示がないためデフォルトの VLAN1 が割り当てられていることが読み取れます。 A. データ用の VLAN と音声用の VLAN は異なる VLAN に分離されるため誤りです。 B. データ用の VLAN と音声用の VLAN が逆になっているため誤りです。 D. 音声 VLAN の設定を行うと、IP 電話から送信される音声データに音声用の VLAN タ グを付加するため誤りです。その VLAN タグ内に優先度をマーキングすることで優先的に 転送することができます。 よって、C が正解となります。

## mock1-27(2.4 LACPモードとchannel-group)

以下の図を参照してください。 Switch1#show etherchannel summary （省略) Group Port-channel Protocol Ports ------+-------------+-----------+--------------------------------- 1 Po1(SU) LACP Gi0/1(P) Gi0/2(P) 2 Po2(SU) LACP Gi0/3(P) Gi0/4(P) 表示結果となるような Port-channel 1 インターフェイスを作成するためのコマ ンドとして正しいものを 2つ選べ。

![図](figs/mock1-q27.png)

- A. (config)#interface GigabitEthernet 0/1 - 2 (config-if-range)#channel-group 1 mode on
- B. (config)#interface GigabitEthernet 0/1 - 2 (config-if-range)#channel-group 1 mode desirable
- C. (config)#interface GigabitEthernet 0/1 - 2 (config-if-range)#channel-group 1 mode auto
- D. (config)#interface GigabitEthernet 0/1 - 2 (config-if-range)#channel-group 1 mode active
- E. (config)#interface GigabitEthernet 0/1 - 2 (config-if-range)#channel-group 1 mode passive

**正解: D、E**

第 9 章 EtherChannel の問題です。show etherchannel summary コマンドに おける Protocol の欄より、ネゴシエーションのプロトコルが LACP であることがわかり ます。LACP には active モードと passive モードという 2 つのモードがあります。なお、 グループ番号には図の Group 欄より 1 が該当します。 A. channel-group 1 mode on はプロトコルを使用せず手動で有効化する場合のコマ ンドのため誤りです。なお、on の場合、Protocol の欄は -（ハイフン）と表示されます。 B、C. channel-group 1 mode desirable は PAgP の設定を行う場合のコマンドのた め誤りです。なお、PAgP の場合、Protocol の欄は PAgP と表示されます。 よって、D、E が正解となります。

## mock1-34(2.5 ルートブリッジの選出)

以下の図を参照してください。 ルートブリッジとしてどのスイッチが選ばれるでしょうか。正しいものを 1 つ選 択してください。

![図](figs/mock1-q34.png)

- A. Switch1
- B. Switch2
- C. Switch3
- D. Switch4

**正解: C**

第 8 章 STP の問題です。ネットワーク内のスイッチのうちルートブリッジを決定 するには、ブリッジ ID を比較し、最も小さい値のスイッチがルートブリッジになります。 ブリッジ ID はブリッジプライオリティと MAC アドレスから構成されており、ブリッジプ ライオリティが MAC アドレスより優先されます。まず、ブリッジプライオリティを比較 すると、Switch3 と Switch4 の 4206 がネットワーク内で最小となります。続いて、そ の 2 台で MAC アドレスを比較すると、Switch3 の 0000.0000.CCCC が最小となるた め、Switch3 がルートブリッジに選出されます。なお、PVST+ におけるブリッジプライ オリティの値は、設定されているブリッジプライオリティの値と VLAN 番号が加算された 値となります。本問の場合、Switch3 には設定されているブリッジプライオリティは 4096、VLAN 番号は 110 のため 4206 となります。 よって、C が正解となります。

## mock1-78(2.9 WLC のセッションと接続上限)

以下の図を参照してください。 ワイヤレス LAN コントローラの GUI 設定で、以下の条件に基づいて設定を行い ます。 ・1 時間経過後に都度再認証を行う ・SSID に接続可能なワイヤレス LAN クライアントの上限数 500 にする 上記の設定を行うために必要な内容として正しく述べられているものを 2つ選べ。

![図](figs/mock1-q78.png)

- A. 「Allow AAA Override」の項目を選択する。
- B. 「Enable Session Timeout」の項目を選択し、値を 3600 に設定する。
- C. 「Maximum Allowed Clients」の項目を 500 に設定する。
- D. 「Maximum Allowed Clients Per AP Radio」の項目を 500 に設定する。
- E. 「P2P Blocking Action」の項目を Drop に変更する。

**正解: B、C**

第 15 章ワイヤレス LAN の構築の問題です。問題文中の条件「1 時間経過後に都 度再認証を行う」の設定を行うには、セッションタイムアウトの有効化を行います。続い て、 「SSID に接続可能なワイヤレス LAN クライアントの上限数 500 にする」の設定を行 うには、最大接続台数の設定を行います。それぞれ「Enable Session Timeout」の項目 と「Maximum Allowed Clients」の項目を設定します。 最大接続台数の設定 よって、B、C が正解となります。
