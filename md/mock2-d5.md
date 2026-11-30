# 模擬試験② ドメイン5 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験②(個人学習用)。対象トピック: 5.6

## mock2-24(5.6 VTY への ACL 適用)

ルータに対してリモートアクセスが可能な端末を、192.168.10.0/24 からのみに制御する設定として正しいコマンドを1つ選べ。

- A.
  ```
  Router(config)#access-list 1 permit 192.168.10.0 0.0.0.255
  Router(config)#line vty 0 4
  Router(config-line)#access-class 1 in
  ```
- B.
  ```
  Router(config)#access-list 1 permit 192.168.10.0 0.0.0.255
  Router(config)#line vty 0 4
  Router(config-line)#access-class 1 out
  ```
- C.
  ```
  Router(config)#access-list 1 permit 192.168.10.0 0.0.0.255
  Router(config)#line vty 0 4
  Router(config-line)#ip access-group 1 in
  ```
- D.
  ```
  Router(config)#access-list 1 permit 192.168.10.0 0.0.0.255
  Router(config)#access-class 1 in
  ```

**正解: A**

ルータへのリモートアクセスを制御するには、VTY のラインコンフィギュレーションモードで access-class コマンドを in 方向で指定し、作成した ACL を適用する。permit で指定された送信元からのみリモートアクセスが可能となる。B: アウトバウンドになっている。C: ip access-group はインターフェイスに適用するコマンドで、VTY ではエラーとなる。D: グローバルコンフィギュレーションモードで指定しており、エラーとなる。

## mock2-25(5.6 インバウンド ACL の動作)

ACL をインバウンドで適用した場合の説明として正しいものを2つ選べ。

- A. ルータからパケットが出ていく際に ACL によるチェックが行われる。
- B. ルーティングなどの処理後に ACL によるチェックが行われる。
- C. ルータ自身が発信する通信はチェックの対象にならない。
- D. 許可された通信はその後ルーティングなどの処理が行われる。

**正解: C、D**

インバウンドでは、インターフェイスにパケットが着信したタイミングで許可または拒否のフィルタリングが行われる。拒否されたパケットはその場で破棄され、許可されたパケットはその後ルーティングなどの処理が行われて転送される。ルータから送信する通信は ACL のチェックの対象外。A はアウトバウンドの説明、B は着信時(ルーティング前)にチェックされるため誤り。

## mock2-35(5.6 フィルタリングされない原因)

ルータに ACL を適用してパケットフィルタリングの設定を行いましたが、本来ブロックされるべき通信がフィルタリングされずに転送されていることがわかりました。原因として考えられるものを2つ選べ。

- A. ACL に permit の条件を記載していないため。
- B. permit any の条件を ACL の先頭行に記述しているため。
- C. permit の条件に登録するワイルドカードマスクを誤ってすべて 0.0.0.0 で設定しているため。
- D. permit の条件に登録するワイルドカードマスクを誤ってすべて 255.255.255.255 で設定しているため。

**正解: B、D**

ACL は上の行から順に処理されるため、先頭行に permit any があると、以降の deny は検索されず、本来ブロックされるべき通信も転送される。ワイルドカードマスクを 255.255.255.255 にするとすべての IP アドレスが該当する(例: permit 192.168.1.0 255.255.255.255 は、ルータ内部で permit 0.0.0.0 255.255.255.255 に変換されて登録される)。A: permit が無いとすべての通信がブロックされる。C: 0.0.0.0 は単体のアドレスのみを許可する指定になり、想定よりも多くの通信がブロックされる。

## mock2-57(5.6 SSH のみを許可する拡張 ACL)

192.168.10.0/28 からの SSH 通信のみを許可する ACL の設定として正しいものを1つ選べ。

- A.
  ```
  Router(config)#ip access-list extended SSH_ACL
  Router(config-ext-nacl)#permit tcp 192.168.10.0 0.0.0.15 host 10.0.0.1 eq 23
  Router(config-ext-nacl)#exit
  Router(config)#interface GigabitEthernet 0/0
  Router(config-if)#ip address 10.0.0.1 255.255.255.0
  Router(config-if)#no shutdown
  Router(config-if)#ip access-group SSH_ACL in
  ```
- B.
  ```
  Router(config)#ip access-list extended SSH_ACL
  Router(config-ext-nacl)#permit tcp 192.168.10.0 0.0.0.15 host 10.0.0.1 eq 22
  Router(config-ext-nacl)#exit
  Router(config)#interface GigabitEthernet 0/0
  Router(config-if)#ip address 10.0.0.1 255.255.255.0
  Router(config-if)#no shutdown
  Router(config-if)#ip access-group SSH_ACL in
  ```
- C.
  ```
  Router(config)#ip access-list extended SSH_ACL
  Router(config-ext-nacl)#permit tcp 192.168.10.0 0.0.0.7 host 10.0.0.1 eq 22
  Router(config-ext-nacl)#exit
  Router(config)#interface GigabitEthernet 0/0
  Router(config-if)#ip address 10.0.0.1 255.255.255.0
  Router(config-if)#no shutdown
  Router(config-if)#ip access-group SSH_ACL in
  ```
- D.
  ```
  Router(config)#ip access-list extended SSH_ACL
  Router(config-ext-nacl)#permit tcp 192.168.10.0 255.255.255.240 host 10.0.0.1 eq 22
  Router(config-ext-nacl)#exit
  Router(config)#interface GigabitEthernet 0/0
  Router(config-if)#ip address 10.0.0.1 255.255.255.0
  Router(config-if)#no shutdown
  Router(config-if)#ip access-group SSH_ACL in
  ```

**正解: B**

名前付き拡張 ACL の設定。インターフェイス以降は各選択肢共通のため、ACL の作成コマンドを比べる。SSH は TCP 22 番、/28 のワイルドカードマスクは 0.0.0.15。A: ポート番号 23(TELNET)を指定している。C: ワイルドカードマスクが 0.0.0.7 になっている。D: ワイルドカードマスクではなくサブネットマスクを指定している。

## mock2-17(5.5 IPsec のみを実装した際の特徴)

IPsec のみを実装した際の特徴として正しいものを1つ選べ。

- A. ARP リクエストなどのブロードキャスト通信を暗号化することができる。
- B. OSPF などで使用されるマルチキャスト通信を暗号化することができる。
- C. サイト間通信などにおけるユニキャスト通信を暗号化することができる。
- D. トンネリングによるカプセル化を行うが、暗号化は行わない。

**正解: C**

IPsec はネットワーク層で動作するセキュリティプロトコルで、ユニキャスト通信にしか対応していない。ブロードキャストやマルチキャストを暗号化するには GRE など別のトンネリングプロトコルを併用する必要がある。A、B: IPsec 単体では暗号化できない。D: IPsec はトンネリングと暗号化の両方を実装できる。

## mock2-20(5.7 ポートセキュリティの最大数)

ポートセキュリティの設定で、ポートセキュリティを有効化し、かつ登録可能なセキュア MAC アドレスの最大数を2に変更するコマンドとして正しいものを1つ選べ。

- A. `switchport port-security` / `switchport port-security maximum 2`
- B. `switchport port-security` / `switchport port-security mac-address 0011.2233.4455` / `switchport port-security mac-address 1111.2222.3333`
- C. `switchport port-security maximum 2`
- D. `switchport port-security` / `switchport port-security mac-address sticky`

**正解: A**

switchport port-security で有効化すると、デフォルトでは1つのセキュア MAC アドレスを登録できる。最大数は switchport port-security maximum <最大数> で変更する。B は手動登録のコマンドで、最大数が1のときに2つ以上登録するとエラーになる。C は有効化していない。D はスティッキーラーニングで、最大数は変わらない。

## mock2-29(5.8 RADIUS の特徴)

RADIUS の特徴として正しいものを2つ選べ。

- A. 認証・認可・アカウントの各機能を分離している。
- B. UDP を使用する。
- C. 標準化されている。
- D. パケット全体を暗号化する。

**正解: B、C**

| 項目 | RADIUS | TACACS+ |
|---|---|---|
| トランスポート層 | UDP | TCP |
| 使用ポート | 1812、1813 | 49 |
| パケットの暗号化 | パスワードだけ | 全体 |
| AAA の対応 | 認証・アカウンティング | 認証・認可・アカウンティング |
| ルータで実行するコマンドの制御 | できない | できる |
| 標準化 | 標準 | Cisco 独自 |

A、D はどちらも TACACS+ の特徴。

## mock2-45(5.1 バックドア型マルウェア)

バックドア型のマルウェアの特徴として正しく述べられているものを1つ選べ。

- A. 正常なプログラムに自らを潜伏させ、自身を複製してさらに他へと感染を拡大させる悪意のあるプログラム。
- B. ネットワークを通じて自己複製し、他のコンピュータに感染を拡大させる悪意のあるプログラム。
- C. 外部からの不正アクセス経路を確立し、攻撃者が認証を回避して侵入できるようにすることを目的とした悪意のあるプログラム。
- D. ユーザのデータを暗号化して使用不能にし、復号のために身代金を要求する悪意のあるプログラム。

**正解: C**

バックドアは、正規の認証手順を回避して不正にアクセスできるようにする裏口を作る。多くは初期侵入の後に設置され、ユーザに気づかれにくく、パッチ適用やウイルス対策ソフトでも発見が困難な場合がある。A はウイルス、B はワーム、D はランサムウェアの説明。

## mock2-46(5.2 物理アクセス制御)

物理アクセス制御の説明として正しいものを1つ選べ。

- A. ファイアウォールによって外部ネットワークから内部ネットワークへの不正なアクセスを制御すること。
- B. EDR などを導入してエンドポイント端末への不正なアクセスを制御すること。
- C. OS やソフトウェアのセキュリティ機能を有効化し不正なアクセスを制御すること。
- D. ネットワーク機器や施設への不正なアクセスを制御すること。

**正解: D**

物理アクセス制御は、機器や施設への立ち入りを制限する対策(鍵付きラック、施錠された部屋、監視カメラ、警報装置、カードリーダー、生体認証装置など)。A は論理アクセス制御。B、C はソフトウェアレベルの対策。

## mock2-47(5.8 AAA ログイン認証の設定)

コンソール接続時のログイン認証の設定を行います。まず RADIUS サーバによる認証を試みますが、RADIUS サーバに接続できない場合はローカル認証を行うようにする設定として正しいものを1つ選べ。

- A. `aaa new-model` / `aaa authentication login loginlist group radius` / `line console 0` / `login authentication loginlist` / `exit`
- B. `aaa new-model` / `aaa authentication login loginlist group radius local` / `username testuser secret testpass` / `line console 0` / `login local` / `exit`
- C. `aaa new-model` / `aaa authentication login loginlist group radius local` / `username testuser secret testpass` / `line console 0` / `login authentication loginlist` / `exit`
- D. `aaa authentication login loginlist group radius` / `username testuser secret testpass` / `line console 0` / `login authentication loginlist` / `exit`

**正解: C**

aaa authentication login <default | リスト名> <認証方式1> [<認証方式2>] で認証方式を指定する。複数指定すると、方式1が失敗したときに方式2へ自動的に切り替わる。作成したリストはラインの login authentication <default | リスト名> で指定する。A は RADIUS のみで、接続できないと認証失敗になる。B は login local によりローカル認証だけが使われる。D は aaa new-model がなく、RADIUS のみの指定でもある。

## mock2-76(5.3 ユーザアカウントの暗号アルゴリズム)

ローカル認証に用いるユーザアカウントを設定する際に、最も強度の高い暗号アルゴリズムを使用して作成するコマンドとして正しいものを1つ選べ。

- A. `username testuser privilege 15 password testpass`
- B. `username testuser secret testpass`
- C. `username testuser algorithm-type scrypt secret testpass`
- D. `username testuser algorithm-type md5 secret testpass`

**正解: C**

MD5 より強力なアルゴリズムとして SHA-256 や Scrypt が導入されており、username コマンドの algorithm-type オプションで指定する。現在最も強度が高く推奨されているのは Scrypt。A はパスワードが平文。B、D は MD5。

## mock2-77(5.1 ブルートフォースアタック)

ブルートフォースアタックについて、正しく述べられているものを1つ選べ。

- A. サーバなどに過剰な負荷をかけることでサービスを妨害する攻撃手法。
- B. パスワードに使用されている文字列を推測し、パスワードが解除できるまで考えられるパターンを繰り返し試行する攻撃手法。
- C. 被攻撃者に対して悪意のある Web サイトに誘導する攻撃手法。
- D. 人の社会的・心理的な弱点を利用して情報を取得する攻撃手法。

**正解: B**

ブルートフォースアタック(総当たり攻撃)は、様々なパターンを試行し続けてパスワードを突破する。単純・短いパスワードは短時間で突破されるため、長く複雑な文字列が推奨される。A は DoS 攻撃、C はフィッシング、D はソーシャルエンジニアリングの説明。

## mock2-87(5.7 スティッキーラーニング)

ポートセキュリティにおいて、通信がインターフェイスに届いた際に送信元 MAC アドレスを登録し、アドレスが自動的に running-config に保存されるようにする設定方法として正しいものを1つ選べ。

- A. 手動で MAC アドレスを登録する。
- B. 動的に MAC アドレスを登録する。
- C. セキュア MAC アドレスの最大数を5にする。
- D. スティッキーラーニングを有効にする。

**正解: D**

自動で登録された MAC アドレスは running-config に保存されず、再起動やインターフェイスの up/down で失われる。スティッキーラーニングを設定すると、自動登録されたアドレスが running-config に保存され、手動登録と同様に永続的に残る。

## mock2-94(5.9 WPA2 の暗号化アルゴリズム)

WPA2 で標準サポートされている暗号化アルゴリズムとして正しいものを1つ選べ。

- A. AES
- B. AES256
- C. TKIP
- D. RC4

**正解: A**

WPA2 では AES が標準採用され、CCMP(Counter Mode with CBC-MAC Protocol)を通じて利用する。標準実装の AES の鍵長は 128 ビット。TKIP は従来の WPA で使われていた方式。

## mock2-96(5.10 WPA2 PSK の ASCII 最小文字数)

ワイヤレス LAN コントローラの GUI で、WPA2 PSK を使用して事前共有鍵を設定する際に、ASCII 形式で入力できる最小文字数はいくつか。正しいものを1つ選べ。

- A. 6
- B. 8
- C. 10
- D. 12

**正解: B**

ASCII 形式の場合は 8〜63 文字で指定する。PSK Format では ASCII か HEX(16進数形式)を選べる(Security > Layer 2 タブ)。

## mock2-16(5.6 ACL の適用コマンド)

以下の図を参照してください。 Router(config)#access-list 20 permit 192.168.10.160 0.0.0.31 Router(config)#interface GigabitEthernet 0/0 Router(config-if)#ip access-list 20 out Router(config-if)#exit 上記コマンドを設定した際の動作として正しいものを 1 つ選択してください。

![図](figs/mock2-q16.png)

- A. 正常に動作し、192.168.10.160/27 からの通信のみが Gi0/0 から転送 される。
- B. 正常に動作し、192.168.10.160/27 からの通信のみが Gi0/0 から受信 される。
- C. ACL は作成されているが、インターフェイスに適用されていない。
- D. ACL のワイルドカードマスクの指定に誤りがあるためコマンドが拒否され る。

**正解: C**

第 5 章 ACL の問題です。設定されているコマンドをチェックします。標準 ACL の番号 20 で作成していますが、書式に問題はなく正常に ACL を作成できています。続い て、Gi0/0 に作成した ACL を適用していますが、ip access-list というコマンドは存在 しません。そのため ACL をインターフェイスに適用できていない状態となります。イン ターフェイスに適用する正しいコマンドは ip access-group コマンドとなります。 よって、C が正解となります。

## mock2-23(5.7 DAI の信頼できないポート)

以下の図を参照してください。 Switch(config)#ip arp inspection vlan 100 Switch(config)#interface GigabitEthernet 0/1 Switch(config-if)#switchport mode access Switch(config-if)#switchport access vlan 100 上記設定がされているスイッチの動作について、正しく述べられているものを 1 つ選択してください。

![図](figs/mock2-q23.png)

- A. DHCP バインディングデータベースに登録されている紐づけと異なる場合 に通信を破棄する。
- B. ARP リクエストは許可し、ARP リプライのみ破棄する。
- C. Gi0/1 は信頼できないポートとなるためすべての通信を破棄する。
- D. 着信する ARP 通信をすべて破棄する。

**正解: A**

第 14 章 ス イ ッ チ の セ キ ュ リ テ ィ 機 能 の 問 題 で す。 表 示 結 果 を 確 認 す る と、 VLAN100 でダイナミック ARP インスペクションが設定されていることが読み取れま す。Gi0/1 が VLAN100 のアクセスポートに設定されているため、Gi0/1 でもダイナ ミック ARP インスペクションが有効化されています。デフォルトでは信頼できないポー トとして動作し、信頼できるポートにするには ip arp inspection trust コマンドを実行 する必要があるため、Gi0/1 は信頼できないポートとして動作していることがわかりま す。ダイナミック ARP インスペクションの信頼できないポートでは、DHCP スヌーピン グバインディングデータベースや手動で作成した対応表を使って ARP 通信のチェックを 行い、一致しない場合はなりすまし通信として破棄します。 よって、A が正解となります。
