# 模擬試験① ドメイン3 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験①(個人学習用)。対象トピック: 3.5

## mock1-28(3.5 HSRP のプリエンプト)

アクティブルータが、再起動後にもアクティブルータとして機能するためのコマンドとして正しいものを1つ選べ。

- A. (config-if)#standby 5 priority 255
- B. (config-if)#standby 5 priority 0
- C. (config-if)#standby 5 preempt
- D. (config-if)#standby 5 track GigabitEthernet 0/0

**正解: C**

アクティブルータが再起動すると、スタンバイルータがアクティブルータとして動作し、元のアクティブルータは起動後もスタンバイルータとなる。プリエンプトを有効にすると、プライオリティが大きいルータが常にアクティブルータになる。A、B はプライオリティの値を変更するコマンド、D はインターフェイストラッキングを設定するコマンド。

## mock1-37(3.5 HSRP の仮想 MAC アドレス)

HSRP のスタンバイグループ 20 における仮想 MAC アドレスとして正しいものを1つ選べ。

- A. 0000.5E00.0114
- B. 0000.5E00.0120
- C. 0000.0C07.AC14
- D. 0000.0C07.AC20

**正解: C**

HSRP の仮想 MAC アドレスは 0000.0C07.ACxx で、xx にはグループ番号を16進数に変換した値が入る。10進数の 20 は16進数で 14。A、B の 0000.5E00.01xx は VRRP で使用される仮想 MAC アドレスで、また B は16進数に変換していない。D はグループ番号をそのまま入れているため誤り。

## mock1-12(3.4.d OSPF ルータ ID)

OSPF ネットワークにおいて、ルータでデフォルトのプライオリティが使用されており、ルータ ID を手動で設定していない場合、ルータ ID にはどの値を使用するでしょうか。正しいものを1つ選べ。なお、ループバックインターフェイスは作成されていないものとします。

- A. 有効な物理インターフェイスの IP アドレスの中で最小の IP アドレス
- B. 有効な物理インターフェイスの IP アドレスの中で最大の IP アドレス
- C. 最も小さい番号を持つインターフェイスの IP アドレス
- D. 最も大きい番号を持つインターフェイスの IP アドレス
- E. ルータ ID は選出されない

**正解: B**

OSPF のルータ ID は、1. コマンドによる手動設定、2. 有効なループバックインターフェイスの IP アドレスの中で最大のもの、3. 有効な物理インターフェイスの IP アドレスの中で最大のもの、の順で決定される。1 と 2 が無い場合は 3 により自動決定される。

## mock1-35(3.4.c DR とのネイバー状態)

OSPF ネイバーが DR に選出された場合、自ルータがそのネイバーと最終的に確立する状態として正しいものを1つ選べ。

- A. Down ステート
- B. 2-Way ステート
- C. Exstart ステート
- D. Full ステート

**正解: D**

マルチアクセスでは各ルータは DR と BDR とアジャセンシーを築き、その状態が Full ステートである。DROther 同士は LSA を直接交換しないため 2-Way で止まる。A は Hello を受け取る前の初期状態、B は相互に認識しネイバー関係を築いている状態、C はマスターとスレーブを選択している状態。

## mock1-50(3.3.b AD が同一の複数スタティックルート)

同一の宛先ネットワークに対して、ネクストホップが異なるスタティックルートを2つ設定します。アドミニストレーティブディスタンス値が同一の場合、ルータは宛先に対してどのルートを通ってパケットを転送するでしょうか。正しいものを1つ選べ。

- A. 最初に設定したスタティックルートを使用してパケットを転送する。
- B. 両方のスタティックルートを使用してパケットを分散しながら転送する。
- C. ネクストホップアドレスが小さいルートを使用してパケットを転送する。
- D. ネクストホップアドレスが大きいルートを使用してパケットを転送する。

**正解: B**

AD 値で最適なルートが決まり、最も小さい値のルートのみがルーティングテーブルに登録される。差がなく最小のルートが複数ある場合は、すべてが登録され、負荷分散しながら転送する。

## mock1-66(3.3.d フローティングスタティックルート)

フローティングスタティックルートを設定する目的として正しく述べられているものを2つ選べ。

- A. ダイナミックルーティングに障害が発生した際にスタティックルートの経路に自動的に切り替えて通信を行うため。
- B. プライマリルートが障害でダウンした際にセカンダリルートに自動的に切り替えて通信を継続するため。
- C. プライマリルートとセカンダリルートの両方を使用して通信を負荷分散するため。
- D. ルータから送信される際にプライマリルートを使用し、ルータへ戻ってくる際にセカンダリルートを使用して負荷分散を行うため。

**正解: A、B**

フローティングスタティックルートは、プライマリルートより AD 値を大きく設定してバックアップとするルートで、障害時に自動的に切り替わる。ダイナミックルーティングの経路のバックアップにも、スタティックルート同士のバックアップにも使える。C はバックアップであり負荷分散はしない点、D は戻りの通信を制御するものではない点が誤り。

## mock1-84(3.2.b スタティックルートとダイナミックルーティングの優先)

ルータである宛先ネットワークに対してスタティックルートが設定されています。その後、ダイナミックルーティングを有効にしたことによって、同一のネットワークのルートをダイナミックルーティングでも学習しました。このときのルータの動作として正しく述べられているものを1つ選べ。

- A. スタティックルートが優先される。
- B. ダイナミックルーティングで学習したルートが優先される。
- C. 両方のルートを使用して負荷分散を行う。
- D. ルーティングプロトコルが無効になる。

**正解: A**

同一ネットワークのルートを複数の方法で学習した場合、AD 値により最適経路のみがルーティングテーブルに登録される。スタティックルートのデフォルトの AD は 1、OSPF は 110 のため、スタティックルートが優先される。

## mock1-5(3.3 フローティングスタティックルート)

図を参照してください Router1(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.2 Router2(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.1 上記構成において、両ルータにデフォルトルートが作成されています。現在設定 されているルートをプライマリルートとし、障害発生時にセカンダリルートへと 自動で切り替えるフローティングスタティックルートを設定します。設定すべき コマンドとして正しいものを 1 つ選択してください。

![図](figs/mock1-q05.png)

- A. Router1(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.6 Router2(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.5
- B. Router1(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.6 1 Router2(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.5 1
- C. Router1(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.6 5 Router2(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.5 5
- D. Router1(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.5 5 Router2(config)#ip route 0.0.0.0 0.0.0.0 192.168.10.6 5

**正解: C**

第 3 章スタティックルーティングの問題です。デフォルトルートにもアドミニス トレーティブディスタンス値を設定することができるため、フローティングスタティック ルートの設定を行い、バックアップのルートを作成することができます。現在作成されて いるデフォルトルートはアドミニストレーティブディスタンス値がデフォルトの 1 のた め、フローティングスタティックルートの設定ではアドミニストレーティブディスタンス 値を 2 以上に設定します。 A、B. ネクストホップの指定は問題ありませんが、アドミニストレーティブディスタン ス値を 1 に設定しておりバックアップのルートとはならないため誤りです。 D. ネクストホップアドレスにそれぞれ自身のインターフェイスのアドレスを指定して いるため誤りです。 よって、C が正解となります。

## mock1-16(3.4 OSPFのHello/Deadタイマー不一致)

以下の図を参照してください。 Router1#show ip ospf interface GigabitEthernet 0/0 GigabitEthernet0/0 is up, line protocol is up Internet Address 172.16.0.1/24, Area 0 Process ID 10, Router ID 172.16.0.1, Network Type BROADCAST, Cost: 1 Transmit Delay is 1 sec, State DR, Priority 1 Designated Router (ID) 172.16.0.1, Interface address 172.16.0.1 No backup designated router on this network Timer intervals configured, Hello 10, Dead 40, Wait 40, Retransmit 5 （省略） Router2#show ip ospf interface GigabitEthernet 0/1 GigabitEthernet0/1 is up, line protocol is up Internet Address 172.16.0.2/24, Area 0 Process ID 10, Router ID 172.16.0.2, Network Type BROADCAST, Cost: 1 Transmit Delay is 1 sec, State DR, Priority 1 Designated Router (ID) 172.16.0.2, Interface address 172.16.0.2 No backup designated router on this network Timer intervals configured, Hello 20, Dead 80, Wait 80, Retransmit 5 （省略） OSPF の設定を行いましたがネイバー関係を築くことができません。正しくネイ バー関係を築くために修正する項目として正しいものを 1 つ選択してください。

![図](figs/mock1-q16.png)

- A. エリア ID を変更する。
- B. プロセス ID を変更する。
- C. ネットワークタイプをポイントツーポイントに変更する。
- D. Hello インターバルを変更する。

**正解: D**

第 4 章 OSPF の 問 題 で す。Router1 は「Hello 10, Dead 40」、Router2 は 「Hello 20, Dead 80」より、両ルータ間で Hello インターバルと Dead インターバルが 一致していないことがわかります。ネイバー関係を築くためには、Hello インターバルと Dead インターバルを隣接するルータで合わせなければなりません。 A. エリア ID は Router1、Router2 ともに「Area 0」と同じエリア ID が設定されてい るため問題ありません。 B. プロセス ID は Router1、Router2 ともに「Process ID 10」と同じプロセス ID が 設定されています。なお、プロセス ID はネイバー関係を築くための条件には入っていない ため、一致していても異なっていてもどちらでも問題ありません。 C. ネットワークタイプはRouoter1、Router2ともに「Network Type BROADCAST」 とブロードキャストが設定されています。変更する必要はありません。 よって、D が正解となります。

## mock1-17(3.1 デフォルトルートでの転送)

以下の図を参照してください。 Router1#show ip route （省略） Gateway of last resort is 204.14.0.254 to network 0.0.0.0 C 192.168.1.0/24 is directly connected, GigabitEthernet0/0 O 192.168.10.0/24 [110/2] via 192.168.1.2, 00:00:49, GigabitEthernet0/0 O 192.168.20.0/24 [110/2] via 192.168.1.2, 00:00:47, GigabitEthernet0/0 C 204.14.0.254/24 is directly connected, GigabitEthernet0/1 S* 0.0.0.0/0 [1/0] via 204.14.0.254 PC から送信された通信をインターネット方向へと転送する際に、Router1 では どのルートを使用するでしょうか。正しいものを 1 つ選択してください。

![図](figs/mock1-q17.png)

- A. ネットワークルート
- B. ホストルート
- C. デフォルトルート
- D. フローティングスタティックルート

**正解: C**

第 3 章スタティックルーティングの問題です。図とルーティングテーブルから、 192.168.10.0/24 と 192.168.20.0/24 のネットワークは OSPF により学習し、イ ンターネット方向にあるその他すべてのネットワークは「S* 0.0.0.0/0」で登録されて いるデフォルトルートに該当し転送される構成になっていることが読み取れます。なお、 選択肢 A のネットワークルートとは「O 192.168.10.0/24」のようにネットワーク単 位で登録されているエントリを指します。 よって、C が正解となります。

## mock1-26(3.4 OSPFネイバー状態とネットワークタイプ)

以下の図を参照してください。 Router1#show ip ospf neighbor Neighbor ID Pri State Dead Time Address Interface 172.16.10.2 0 FULL/ - 00:00:34 172.16.10.2 GigabitEthernet0/0 Router1 で OSPF ネイバーである Router2 の状態を確認したところ、上記の表 示結果を得られました。両ルータで設定されているコマンドとして正しいものを 1 つ選択してください。

![図](figs/mock1-q26.png)

- A. (config)#interface GigabitEthernet 0/0 (config-if)#ip ospf 1 priority 0
- B. (config)#interface GigabitEthernet 0/0 (config-if)#ip ospf cost 10
- C. (config)#router ospf 1 (config-router)#passive-interface GigabitEthernet 0/0
- D. (config)#interface GigabitEthernet 0/0 (config-if)#ip ospf network point-to-point

**正解: D**

第 4 章 OSPF の問題です。表示結果を確認すると、State 欄が「Full/ - 」となっ ています。DR と BDR を選出しないネットワークのタイプではこのような表示になりま す。通常、イーサネット環境ではデフォルトのネットワークタイプがブロードキャストと なっているため DR と BDR を選出しますが、ポイントツーポイントに変更するとこのよ うな表示となります。なお、ネットワークタイプがそろっていないとネイバーを築くこと はできないため、両ルータとも変更されていることが読み取れます。 A. プライオリティ値を 0 に設定すると DR および BDR に選出されなくなります。その 際 State 欄は「FULL/DROTHER」のように表示されるため誤りです。 B. インターフェイスのコスト値を設定してもネイバー関係に影響はないため誤りです。 C. パッシブインターフェイスは Hello パケットの送受信を停止する設定です。DR や BDR の選出とは無関係のため誤りです。 よって、D が正解となります。

## mock1-36(3.4 OSPFアジャセンシーの条件)

以下の図を参照してください。 Router1 と Router2 が正しくアジャセンシーを形成できるような設定として正 しいものを 1 つ選択してください。

![図](figs/mock1-q36.png)

- A. Router1#show running-config interface GigabitEthernet0/0 ip address 192.168.20.1 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 1.1.1.1 ! R2#show running-config interface GigabitEthernet0/1 ip address 192.168.20.2 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 2.2.2.2 !
- B. R1#show running-config interface GigabitEthernet0/0 ip address 192.168.20.1 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 1.1.1.1 ! R2#show running-config interface GigabitEthernet0/1 ip address 192.168.20.2 255.255.255.252 ip mtu 1400 ip ospf 20 area 0 ! router ospf 20 router-id 2.2.2.2 !
- C. R1#show running-config interface GigabitEthernet0/0 ip address 192.168.20.1 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 1.1.1.1 ! R2#show running-config interface GigabitEthernet0/1 ip address 192.168.20.2 255.255.255.252 ip ospf 20 area 1 ! router ospf 20 router-id 2.2.2.2 !
- D. R1#show running-config interface GigabitEthernet0/0 ip address 192.168.20.1 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 1.1.1.1 ! R2#show running-config interface GigabitEthernet0/1 ip address 192.168.20.2 255.255.255.252 ip ospf 20 area 0 ! router ospf 20 router-id 1.1.1.1 !

**正解: A**

第 4 章 OSPF の問題です。ネイバー関係を築くためには、Hello インターバル、 Dead インターバル、サブネットマスク、エリア ID、スタブフラグ、認証の情報を隣接す るルータと合わせておく必要があります。また、MTU のサイズが異なるとネイバー関係 は築くことができてもアジャセンシーを築くことができないため注意が必要です。OSPF では各ルータはルータ ID によって識別されますが、ルータ ID は重複しない一意の値を設 定しなければなりません。 B. MTU の値が異なるためアジャセンシーを築くことができません。 C. エリア ID が異なるためネイバー関係を築くことができません。 D. ルータ ID が一致しているためネイバー関係を築くことができません。 よって、A が正解となります。

## mock1-46(3.2 ロンゲストマッチとメトリック)

以下の図を参照してください。 Router#show ip route （省略） Gateway of last resort is 192.168.1.1 to network 0.0.0.0 172.16.0.0/16 is variably subnetted, 4 subnets, 4 masks S 172.16.0.0/16 [1/0] via 192.168.1.1 S 172.16.1.0/24 [1/0] via 192.168.2.1 O 172.16.1.128/25 [110/64] via 192.168.3.1, 00:00:41, Serial0/1/2 D 172.16.1.160/27 [90/3072] via 192.168.4.1, 00:14:09, Serial0/1/3 C 192.168.1.0/24 is directly connected, Serial0/1/0 C 192.168.2.0/24 is directly connected, Serial0/1/1 C 192.168.3.0/24 is directly connected, Serial0/1/2 C 192.168.4.0/24 is directly connected, Serial0/1/3 S* 0.0.0.0/0 [1/0] via 192.168.1.1 上記ルーティングテーブルを持つルータにおいて、172.16.1.200 宛へのルー トのメトリックはいくつでしょうか。正しいものを 1 つ選択してください。

![図](figs/mock1-q46.png)

- A. 1
- B. 64
- C. 90
- D. 110
- E. 3072

**正解: B**

第 3 章ダイナミックルーティングの問題です。172.16.1.200 宛のパケットは ル ー テ ィ ン グ テ ー ブ ル 上 の「172.16.0.0/16」、「172.16.1.0/24」、「172.16.1. 128/25」の 3 つのエントリに該当します。複数のエントリに該当する場合、ロンゲスト マッチの法則によりプレフィックスが最も長いエントリのルートを使用します。この場 合 、「 O 1 7 2 . 1 6 . 1 . 1 2 8 / 2 5 [ 1 1 0 / 6 4 ] v i a 1 9 2 . 1 6 8 . 3 . 1 , 0 0 : 0 0 : 4 1 , Serial0/1/2」のエントリとなります。[110/64] の値は、それぞれアドミニストレー ティブディスタンス値とメトリックを示しているため、64 が該当ルートのメトリックと なります。 よって、B が正解となります。

## mock1-48(3.4 OSPF の network コマンド)

以下の図を参照してください。 Router1 と Router2 が OSPF のシングルエリアで隣接関係を確立できるよう に Router1 を設定する必要があります。Router1 に適用すべきコマンドとして 正しいものを 1 つ選択してください。

![図](figs/mock1-q48.png)

- A. Router1(config)#router ospf 10 Router1(config-router)#network 172.16.10.0 0.0.0.3 area0 Router1(config-router)#network 192.168.10.0 0.0.0.255 area0
- B. Router1(config)#router ospf 10 Router1(config-router)#network 172.16.10.0 0.0.0.3 area0 Router1(config-router)#network 192.168.20.0 0.0.0.255 area0
- C. Router1(config)#router ospf 100 Router1(config-router)#network 172.16.10.0 0.0.0.252 area0 Router1(config-router)#network 192.168.10.0 0.0.0.255 area0
- D. Router1(config)#router ospf 100 Router1(config-router)#network 172.16.10.0 0.0.0.3 area0 Router1(config-router)#network 192.168.20.0 255.255.255.0 area0

**正解: A**

第 4 章 OSPF の問題です。OSPF では network コマンドを使用して OSPF を有 効化したい自身のインターフェイスを指定します。ワイルドカードマスクを使用する点に 注意してください。 B. network 192.168.20.0 0.0.0.255 area0 では自身のインターフェイスを指定 できていないため誤りです。 C. network 172.16.10.0 0.0.0.252 area0 ではワイルドカードマスクの指定に誤 りがあります。 D. network 192.168.20.0 255.255.255.0 area0 ではワイルドカードマスクで はなくサブネットマスクを指定しているため誤りです。 よって、A が正解となります。

## mock1-73(3.3 IPv6 フローティングスタティック)

以下の図を参照してください。 Router1 GigabitEthernet0/0 ：2001:1::1/64 GigabitEthernet0/1 ：2001:3::1/64 Loopback1 ：2001::1/128 Router2 GigabitEthernet0/0 ：2001:2::1/64 GigabitEthernet0/1 ：2001:1::2/64 Loopback1 ：2002::1/128 Router3 GigabitEthernet0/0 ：2001:3::2/64 GigabitEthernet0/1 ：2001:2::2/64 Loopback1 ：2003::1/128 Router1、Router2、Router3 に対して図のように IPv6 アドレスを設定しまし た。続いて、Router2 で Router1 のループバックインターフェイスへ到達する ためのルートを設定します。Router2 から Router1 へと直接送るルートをプラ イマリルートとして使用し、Router3 を経由して Router1 へと送るルートを バックアップルートとして使用するために設定すべきコマンドはどれでしょう か。正しいものを 2つ選べ。

![図](figs/mock1-q73.png)

- A. Router2(config)#ipv6 route 2001::1/128 2001:1::1
- B. Router2(config)#ipv6 route 2001::1/128 2001:1::1 10
- C. Router2(config)#ipv6 route 2001::1/128 2001:2::2
- D. Router2(config)#ipv6 route 2001::1/128 2001:2::2 10

**正解: A、D**

第 10 章 IPv6 の問題です。問題文よりアドミニストレーティブディスタンス値を 変更するフローティングスタティックルートの問題とわかります。プライマリルートであ る Router1 へ直接送るルートのアドミニストレーティブディスタンス値を、バックアッ プルートである Router3 を経由するルートよりも小さく設定します。選択肢より、プライ マリルートのアドミニストレーティブディスタンス値を 1、バックアップルートは 10 に 設定します。 よって、A、D が正解となります。

## mock1-77(3.4 デフォルトルートの配布)

以下の図を参照してください。 Router1#show ip route Gateway of last resort is not set C 192.168.10.0/24 is directly connected, GigabitEthernet0/0 O 192.168.20.0/24 [110/2] via 192.168.10.2, 00:03:24, GigabitEthernet0/0 Router1#show running-config | begin router ospf router ospf 100 router-id 10.10.10.10 network 192.168.10.0 0.0.0.255 area 0 ! Router2#show ip route Gateway of last resort is not set C 192.168.10.0/24 is directly connected, GigabitEthernet0/1 C 192.168.20.0/24 is directly connected, GigabitEthernet0/0 Router2#show running-config | begin router ospf router ospf 200 router-id 20.20.20.20 default-information originate network 192.168.10.0 0.0.0.255 area 0 ! Router2 で defalut-information originate コ マ ン ド が 入 力 さ れ ま し た が、 Router1 からインターネットへ接続ができません。インターネット接続ができ るようにするためには、どの設定を行えばよいでしょうか。正しいものを 1 つ選 択してください。なお、Router1 と Router2 には OSPF に関する設定は正しく されているものとします。

![図](figs/mock1-q77.png)

- A. Router1 にネクストホップを 192.168.10.2 としたデフォルトルートを 設定する。
- B. Router2 に出力インターフェイスを GigabitEthernet 0/0 としたデフォ ルトルートを設定する。
- C. Router1 にも defalut-information originate コマンドを入力する。
- D. Router2 に always オプションを追加した defalut-information originate コマンドを設定する。

**正解: B**

第 4 章 OSPF の問題です。Router1 からインターネットへの接続ができない原因 として、図より Router1 と Router2 でデフォルトルートの設定がされていないことが読 み取れます。Router2 で default-information originate コマンドが入力されているた め、Router2 にデフォルトルートを作成すると、Router1 に OSPF を通じてデフォルト ルートを配布することができます。 A. Router1 にデフォルトルートを設定しても、R2 にデフォルトルートの設定がされ ていないため、インターネットへ接続することができません。 C. Router1 に defalut-information originate コマンドを入力しても、両ルータにデ フォルトルートが設定されないため、インターネットへ接続することはできません。 D. Router2 に defalut-information originate always コ マ ン ド を 入 力 す る と、 Router1 には Router2 へ向かうデフォルトルートが配布されますが、Router2 にはデ フォルトルートの設定がされないため、インターネットへ接続することができません。 よって、B が正解となります。

## mock1-81(3.2 ロンゲストマッチの判定)

以下の図を参照してください。 Router#show ip route （省略） Gateway of last resort is not set 10.0.0.0/24 is subnetted, 2 subnets C 10.10.1.0/24 is directly connected, GigabitEthernet0/0 C 10.10.2.0/24 is directly connected, GigabitEthernet0/1 172.16.0.0/16 is variably subnetted, 4 subnets, 4 masks O 172.16.1.0/24 [110/3] via 10.10.1.1, 00:00:07 GigabitEthernet0/0 O 172.16.1.128/25 [110/9] via 10.10.1.2, 00:00:08 GigabitEthernet0/0 O 172.16.1.160/27 [110/4] via 10.10.1.3, 00:00:08 GigabitEthernet0/0 O 172.16.1.192/26 [110/5] via 10.10.1.4, 00:00:06 GigabitEthernet0/0 上記ルーティングテーブルを持つルータにおいて、172.16.1.200 宛へはどの ネクストホップのルートを使用して転送するでしょうか。正しいものを 1 つ選択 してください。

![図](figs/mock1-q81.png)

- A. 10.10.1.1
- B. 10.10.1.2
- C. 10.10.1.3
- D. 10.10.1.4

**正解: D**

第 3 章ダイナミックルーティングの問題です。ルーティングテーブルから、 172.16.1.200 宛の通信は「172.16.1.0/24」、「172.16.1.128/25」、「172.16. 1.192/26」の 3 つのエントリに該当しています。複数のエントリに該当する場合、ロン ゲストマッチの法則によりプレフィックスが最も長いエントリのルートを使用します。こ の場合、 「O 172.16.1.192/26 [110/5] via 10.10.1.4, 00:00:06 GigabitEthernet 0/0」のエントリとなり、ネクストホップは 10.10.1.4 であることがわかります。 よって、D が正解となります。

## mock1-88(3.4 DR 選出とプライオリティ)

以下の図を参照してください。 各ルータのプライオリティはデフォルトの値を使用し、ルータ ID は手動で設定 せずに自動で選出されています。Router1 を DR に選出するために必要な設定と して正しいものを 1 つ選択してください。

![図](figs/mock1-q88.png)

- A. Router1 で IP アドレス 172.16.10.1/32 に設定したループバックイン ターフェイスを作成し、そのアドレスがルータ ID に選出されるようにする。
- B. Router1 の両インターフェイスをネイバールータよりも低いプライオリ ティに設定する。
- C. Router1 の両インターフェイスをネイバールータよりも高いプライオリ ティに設定する。
- D. Router1 のルータ ID を 1.1.1.1 に手動で設定する。

**正解: C**

第 4 章 OSPF の問題です。問題文の条件から、各ルータのプライオリティは 1、 ル ー タ ID は そ れ ぞ れ Router1 が 192.168.20.1、Router2 が 192.168.30.1、 Router3 が 192.168.30.2 であることが読み取れます。Router1 を DR に選出するに は、プライオリティもしくはルータ ID を Router2 や Router3 より高い値に設定する必 要があります。 A、D. プライオリティが同じ場合、ルータ ID を高く設定することで DR に選出するこ ともできますが、どちらの選択肢も Router2 や Router3 よりも小さい値に設定している ため誤りです。 B. Router2 や Router3 よりも低いプライオリティ値に設定しても DR に選出される ことはありません。 よって、C が正解となります。

## mock1-90(3.2 ロンゲストマッチの優先順位)

以下の図を参照してください。 Router#show ip route （省略） S 10.10.0.0/24 [1/0] via 192.168.100.1 O 10.10.0.0/26 [110/5] via 192.168.100.2 D 10.10.0.0/22 [90/2816] via 192.168.100.3 B 10.10.0.0/28 [20/0] via 192.168.100.4 上記ルーティングテーブルを持つルータにおいて、10.10.0.1 宛へはどのルー トを使用して転送するでしょうか。正しいものを 1 つ選択してください。

![図](figs/mock1-q90.png)

- A. 10.10.0.1 が含まれるルートの中で最もプレフィックスが長い BGP の ルート。
- B. 10.10.0.1 が含まれるルートの中で最もプレフィックスが短い EIGRP の ルート。
- C. 10.10.0.1 が含まれるルートの中で最もメトリックが小さい OSPF のルー ト。
- D. 10.10.0.1 が含まれるルートの中で最もアドミニストレーティブディスタ ンス値が小さいスタティックルート。

**正解: A**

第 3 章ダイナミックルーティングの問題です。ルーティングテーブルを確認する と、10.10.0.1 宛の通信は 4 つのすべてのエントリに該当していることがわかります。複 数のエントリに該当する場合、ロンゲストマッチの法則によりプレフィックスが最も長い ルート、すなわち「B 10.10.0.0/28」となっている BGP のルートを使用して転送する ことになります。 よって、A が正解となります。
