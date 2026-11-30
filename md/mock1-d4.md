# 模擬試験① ドメイン4 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験①(個人学習用)。対象トピック: 4.4、4.7、4.8
出典: 書籍『CCNA 200-301』読者特典 模擬試験①(個人学習用)。対象トピック: 4.1、4.2、4.3、4.5、4.6、4.8

## mock1-3(4.8 SSH の設定コマンド)

ルータで SSH を有効にする場合に必要となるコマンドを3つ選べ。

- A. (config)#ip domain-lookup
- B. (config-line)#transport input telnet
- C. (config)#crypto key generate rsa modulus 1024
- D. (config)#username user01 password pass01
- E. (config)#hostname RouterA

**正解: C、D、E**

SSH を有効にする手順: ①ホスト名、②ドメイン名、③RSA暗号鍵の生成、④ユーザアカウントの作成、⑤ローカル認証(login local)、⑥SSH接続の許可(transport input ssh)、⑦SSHバージョン(ip ssh version 2)。modulus オプションで鍵サイズを指定すると、鍵の長さの入力は求められない。A は DNS 名前解決を有効にするコマンドで不要。B は TELNET のみ許可するため SSH で接続できなくなる。

## mock1-59(4.8 SSH を有効化するための条件)

Cisco ルータで SSH を有効化するために必要な条件として正しいものを3つ選べ。

- A. 暗号化機能を含む k9 版の IOS イメージを搭載している必要がある。
- B. ホスト名とドメイン名が設定されている必要がある。
- C. VTY パスワードが設定されている必要がある。
- D. TELNET を使用した接続が無効化されている必要がある。
- E. ユーザ名とパスワードによる認証が設定されている必要がある。

**正解: A、B、E**

暗号化機能に対応した IOS イメージ(show version で「K9」の表記を確認)、ホスト名・ドメイン名、ユーザ名とパスワードによる認証(ローカル認証)が必要。C: SSH 接続では VTY パスワードによる認証はできない。D: TELNET の無効化は必須ではない(推奨はされる)。

## mock1-7(4.4 SNMP メッセージタイプ)

次の SNMP メッセージタイプのうち、SNMP エージェントから SNMP マネージャへと自発的に送信され、確認応答が求められるメッセージはどれか。正しいものを1つ選べ。

- A. GetRequest
- B. SetRequest
- C. Trap
- D. InformRequest

**正解: D**

InformRequest は状態の変化が起こった際にエージェントから自発的にマネージャへ送信され、応答を要求する。再送処理が可能で確実に通知できる。A、B は SNMP マネージャからエージェントへ送信されるメッセージ。C は自発的に送信される点は同じだが確認応答を行わない。

## mock1-14(4.7 優先度を付加するフィールド)

IP ヘッダ内に用意されている優先度を付加するためのフィールドとして正しいものを1つ選べ。

- A. Type of Service
- B. Class of Service
- C. PCP
- D. PHB

**正解: A**

QoS では IP ヘッダ内の ToS フィールドや IEEE 802.1Q タグ内の CoS フィールドに優先順位を表す値を付加する。B、C は IEEE 802.1Q タグ内のフィールド(PCP と CoS は同義)。D の PHB は ToS フィールド内の DSCP の値に基づいた動作を指す用語。

## mock1-31(4.7 シェーピング)

QoS において、設定値や CIR を超えたトラフィックをバッファに一時的に保持し、順次送信する機能として正しいものを1つ選べ。

- A. ポリシング
- B. シェーピング
- C. LLQ
- D. WRED

**正解: B**

QoS は輻輳管理・輻輳回避・帯域制御の3つに分類され、帯域制御にはポリシングとシェーピングがある。シェーピングは超過分を破棄せずバッファに保持し、均して順次送信する。A は超過分を破棄する。C の LLQ は輻輳管理のキューイング方式、D の WRED は輻輳回避の方式。
## mock1-4(4.1 ダイナミック NAT の設定)

192.168.10.0/24 のネットワークを 100.10.0.1 から 100.10.0.3 までのアドレスに変換するダイナミック NAT の設定として、正しいコマンドを1つ選べ。

- A. ip nat inside source static を3行(192.168.10.0 255.255.255.0 を 100.10.0.1〜.3 にそれぞれ対応付け)+ inside/outside 設定
- B. ip nat pool NAT_TEST 100.10.0.1 100.10.0.3 prefix-length 24 / access-list 1 permit 192.168.10.0 255.255.255.0 / ip nat inside source list 1 pool NAT_TEST + inside/outside 設定
- C. ip nat pool NAT_TEST 100.10.0.1 100.10.0.3 prefix-length 24 / access-list 1 permit 192.168.10.0 0.0.0.255 / ip nat inside source list 1 pool NAT_TEST + inside/outside 設定
- D. ip nat pool NAT_TEST 100.10.0.1 100.10.0.3 prefix-length 24 / access-list 1 permit 192.168.10.0 0.0.0.255 / ip nat outside source list 1 pool NAT_TEST + inside/outside 設定

(各選択肢の全文は web/bank.json の mock1-4 を参照)

**正解: C**

ACL で変換対象(内部ローカル)を指定し、ip nat pool でプールを作り、ip nat inside source list で紐づける。A はスタティック NAT のコマンド。B は ACL にワイルドカードマスクでなくサブネットマスクを使っている。D は ip nat outside source list ではなく inside source list を使う。

## mock1-10(4.3 DNS ルックアップ)

ホスト名を指定して Telnet 接続を行う際に用いられる機能として正しいものを1つ選べ。

- A. DNS ルックアップ
- B. SSH
- C. SNMP
- D. AAA

**正解: A**

DNS ルックアップは、DNS を用いてホスト名から IP アドレスを調べる。B は遠隔操作のプロトコル、C は機器の状態の監視・情報収集のプロトコル、D は Authentication、Authorization、Accounting の頭文字。

## mock1-62(4.6 DHCP リレーエージェント)

DHCP クライアントと DHCP サーバが同一ネットワーク上に存在しない場合、DHCP DISCOVER を DHCP サーバに転送するために設定される機能として正しいものを1つ選べ。

- A. NAT
- B. DHCP リレーエージェント
- C. DNS
- D. デフォルトルート

**正解: B**

DHCP DISCOVER と DHCP REQUEST はブロードキャストで送信されるため、異なるネットワークのサーバには届かない。これをサーバへ転送する機能が DHCP リレーエージェント。A は IP アドレスの変換、C は名前解決、D は宛先不明のパケットの送信先を指定する設定。

## mock1-63(4.2 時刻の手動設定)

ルータの日付と時刻を手動で設定する場合のコマンドとして正しいものを1つ選べ。

- A. (config)#ntp server
- B. (config)#ntp master
- C. (config)#clock timezone
- D. (config)#clock set

**正解: D**

手動でシステム時刻を設定するのは clock set コマンド。A は NTP クライアント、B は NTP サーバの設定、C はタイムゾーンの設定。

## mock1-69(4.5 通知レベルのシステムログ)

Syslog サーバに通知レベルのシステムログが記録される場合、Cisco ルータ上でどのような事象が発生したと考えられるか。正しいものを1つ選べ。

- A. ポートセキュリティの違反を検知しエラーディセーブルになった。
- B. インターフェイスがシャットダウンされた。
- C. BPDU ガードが設定されているポートで BPDU を検知した。
- D. ルートガードによりポートがブロックされた。

**正解: B**

通知レベルは重大度 5 で、インターフェイスの起動・停止への移行、システムの再起動メッセージなどが該当する。A、C、D は重大度レベル 2「重大」の情報に該当する。

## mock1-76(4.5 重大度による振り分け)

Syslog サーバを設定する際、システムログを重大度に基づいて振り分けするにはどの基準を用いる必要があるか。正しいものを1つ選べ。

- A. ファシリティ
- B. レベル
- C. タイムスタンプ
- D. シーケンス番号

**正解: B**

重大度に応じてレベルが分けられている。A のファシリティはシステムログの種類。C のタイムスタンプはログ先頭の時間表記。D のシーケンス番号はメッセージに付与される通し番号で、デフォルトでは表示されない。

## mock1-1(4.6 DHCPクライアントとリレー設定)

以下の図を参照してください。 Router1 の Gi0/0 が DHCP サーバから IP アドレスを取得する設定を行います。 Router1 と Router2 の設定として正しいものを 2つ選べ。なお、 DHCP サーバの設定は完了しているものとします。

![図](figs/mock1-q01.png)

- A. Router1(config)#interface GigabitEthernet 0/0 Router1(config-if)#ip helper-address 192.168.20.254
- B. Router1(config)#interface GigabitEthernet 0/0 Router1(config-if)#ip address dhcp Router1(config-if)#no shutdown
- C. Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#ip helper-address 192.168.20.254
- D. Router2(config)#interface GigabitEthernet 0/1 Router2(config-if)#ip helper-address 192.168.20.254
- E. Router2(config)#interface GigabitEthernet 0/0 Router2(config-if)#ip address dhcp Router1(config-if)#no shutdown

**正解: B、D**

第 6 章 DHCP の問題です。Router1 の Gi0/0 が DHCP クライアントとなりま す。DHCP クライアントの設定をするには、ip address dhcp コマンドを実行します。 DHCP クライアントである Router1 と DHCP サーバが異なるネットワークに存在して いる場合、Router2 に DHCP リレーエージェントの設定を行います。DHCP リレーエー ジェントの設定は、DHCP DISCOVER などのブロードキャストが着信するインターフェ イスで行うため、Gi0/1 で ip helper-address コマンドを実行し、サーバの IP アドレス を指定します。 A. ip helper-address コマンドは Router2 に設定するため誤りです。 C. ip helper-address コマンドは DHCP クライアントからのブロードキャストが着信 するインターフェイスで行うため誤りです。 E. ip address dhcp コマンドは Router1 に設定するため誤りです。 よって、B、D が正解となります。

## mock1-70(4.8 SSH 設定の必須コマンド)

以下の図を参照してください。 Router(config)#hostname Router1 Router1(config)#ip domain-name test.com Router1(config)#ip host test.com 192.168.1.1 Router1(config)#crypto key generate rsa modulus 2048 Router1(config)#username testuser password testpass Router1(config)#line vty 0 4 Router1(config-line)#login local Router1(config-line)#transport input ssh Router1(config-line)#exec-timeout 5 0 Router1(config-line)#exit Router1(config)#ip ssh version 2 ルータに上記の設定を行いました。SSH の設定で不要なコマンドを 2つ選べ。

![図](figs/mock1-q70.png)

- A. Router1(config)#ip domain-name test.com
- B. Router1(config)#ip host test.com 192.168.1.1
- C. Router1(config)#username testuser password testpass
- D. Router1(config-line)#exec-timeout 5 0

**正解: B、D**

第 2 章 SSH の問題です。SSH の設定は以下の 7 つの項目を行います。 ① ホスト名を設定する ② ドメイン名を設定する ③ RSA 暗号鍵を生成する ④ ユーザアカウントを作成する ⑤ ローカル認証を設定する ⑥ SSH の接続許可を設定する ⑦ SSH のバージョンを設定する B の ip host コマンドは手動でホスト名と IP アドレスの紐づけを登録するコマンドで す。また D の exec-timeout コマンドは無操作状態での自動ログアウトの時間を設定する コマンドです。 よって、B、D が正解となります。

## mock1-95(4.1 NAPT の変換対象リスト)

以下の図を参照してください。 Router1(config)#interface GigabitEthernet 0/0 Router1(config-if)#ip address 192.168.10.1 255.255.255.0 Router1(config-if)#ip nat inside Router1(config)#interface GigabitEthernet 0/1 Router1(config-if)#ip address 192.168.20.1 255.255.255.0 Router1(config-if)#ip nat inside Router1(config)#interface GigabitEthernet 0/2 Router1(config-if)#ip address 100.1.1.1 255.255.255.0 Router1(config-if)#ip nat outside Router1(config)#access-list 30 permit 192.168.10.0 0.0.0.255 Router1(config)#ip nat inside source list 30 interface GigabitEthernet0/2 overload Router1 に上記の設定を行った後、192.168.20.0/24 のネットワークからイ ンターネット方向へ ping を送信したところ、通信が失敗してしまいました。通信 が成功するために必要な追加の設定として正しいものを 1 つ選択してください。 なお、192.168.10.0/24 のネットワークからインターネット方向への ping は 成功しています。

![図](figs/mock1-q95.png)

- A. no shutdown コマンドを入力する。
- B. 192.168.10.0/24と192.168.20.0/24 を対象とするスタティックNAT を設定する。
- C. overload を削除し、ダイナミック NAT として設定する。
- D. 192.168.20.0/24 を permit に含むリストを作成する。

**正解: D**

第 6 章 NAT の問題です。入力されたコマンドより、NAPT の設定が行われている こ と が わ か り ま す。 変 換 の 対 象 と な る 内 部 ロ ー カ ル ア ド レ ス の リ ス ト は 192.168.10.0/24 を permit に含むよう設定されていますが、192.168.20.0/24 が 含 ま れ て い な い た め 通 信 が 失 敗 す る こ と が 読 み 取 れ ま す。access-list 30 permit 192.168.20.0 0.0.0.255 を追加することで、192.168.20.0/24 のネットワークも 変換対象となり、NAPT により正しく変換されインターネット方向と通信が可能となりま す。 よって、D が正解となります。
