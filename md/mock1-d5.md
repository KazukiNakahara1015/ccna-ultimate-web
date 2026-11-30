# 模擬試験① ドメイン5 問題集

出典: 書籍『CCNA 200-301』読者特典 模擬試験①(個人学習用)。対象トピック: 5.1、5.2、5.7、5.8

## mock1-13(5.1 ソーシャルエンジニアリング)

ソーシャルエンジニアリングに分類される攻撃手法として正しいものを3つ選べ。

- A. フィッシング
- B. バッファオーバーフロー
- C. ブルートフォースアタック
- D. スミッシング
- E. ショルダーハッキング

**正解: A、D、E**

ソーシャルエンジニアリング攻撃は、人の社会的・心理的な隙や油断を突いて情報を盗み取る攻撃手法の総称。B は巨大なデータを送り付けてプログラムの誤作動を起こさせる攻撃、C はパスワードの文字列を試行し続ける攻撃。

## mock1-22(5.7 ポートセキュリティのモード)

許可されていない MAC アドレスからのフレームを破棄し、インターフェイスを停止させずに SNMP トラップや Syslog メッセージを生成するポートセキュリティのモードとして正しいものを1つ選べ。

- A. protect
- B. restrict
- C. transparent
- D. shutdown

**正解: B**

| モード | フレームの破棄 | SNMPトラップ | Syslog | 違反カウンタ | シャットダウン |
|---|---|---|---|---|---|
| protect | する | 送信しない | 生成しない | 増加しない | しない |
| restrict | する | 送信する | 生成する | 増加する | しない |
| shutdown | する | 送信する | 生成する | 増加する | する |

## mock1-23(5.7 DHCP スヌーピングの信頼ポート)

DHCP スヌーピングの信頼できるポートと信頼できないポートの説明として正しいものを2つ選べ。

- A. スイッチのポートは、デフォルトで信頼できるポートになる。
- B. スイッチのポートは、デフォルトで信頼できないポートになる。
- C. 信頼できないポートに着信する通信はすべて破棄される。
- D. 正規の DHCP サーバが接続されるポートは信頼できるポートに設定する。
- E. 誰でも接続できるようなポートは信頼できるポートに設定する。

**正解: B、D**

設定を行うとポートはデフォルトで信頼できないポートになり、そこから届く DHCP OFFER や DHCP ACK はブロックされる。DHCP DISCOVER や DHCP REQUEST はブロックされないため、C は誤り。誰でも接続できるポートは信頼できないポートにする(E は誤り)。

## mock1-33(5.1 ダブルタギング攻撃の対策)

ダブルタギング攻撃を防ぐために有効な対策として正しいものを2つ選べ。

- A. VACL を適用して通信を制御する。
- B. ネイティブ VLAN を未使用の VLAN 番号に変更する。
- C. ポートセキュリティの設定をする。
- D. 未使用のポートには何も設定を入れないでおく。
- E. ダイナミック ARP インスペクションの設定をする。

**正解: A、B**

ダブルタギング攻撃はネイティブ VLAN を悪用する攻撃。対策は、VACL の適用、アクセスポートに VLAN1 以外を割り当てる、ネイティブ VLAN を未使用の VLAN 番号にする、ネイティブ VLAN でもタグを付加する設定にする、など。

## mock1-56(5.8 IEEE 802.1X)

デジタル証明書などを使用して、クライアント端末によるネットワークへの不正アクセスを防ぐ技術として正しいものを1つ選べ。

- A. DHCP スヌーピング
- B. ダイナミック ARP インスペクション
- C. ポートセキュリティ
- D. IEEE 802.1X

**正解: D**

IEEE 802.1X 認証は、端末がネットワークにアクセスする前に、ユーザ ID やパスワード、デジタル証明書、資格情報などで認証を行う。A、B はなりすまし攻撃(スプーフィング攻撃)から保護する機能。C は MAC アドレスを基にアクセスの可否を判断する。

## mock1-57(5.1 SYN フラッド)

攻撃対象の TCP リソースが枯渇するまで TCP コネクションのメッセージを大量に送り付ける攻撃の名称として正しいものを1つ選べ。

- A. SYN フラッド
- B. バッファオーバーフロー
- C. ファーミング
- D. スプーフィング

**正解: A**

送信元を偽って SYN メッセージを大量に送り、最後の ACK を返さないことで未確立の TCP コネクションを大量に残させ、サービスを妨害する。B は巨大なデータでプログラムを誤作動させる手法、C は DNS 情報や hosts ファイルの改ざんで偽サイトへ誘導する手法、D はなりすましの総称(SYN フラッドもその一つ)。

## mock1-58(5.1 AMP)

次世代ファイアウォールの機能の一つである AMP の説明として正しいものを1つ選べ。

- A. パケットをアプリケーション単位で識別・フィルタリングする。
- B. 未知のマルウェアの疑いがあるファイルを検知した際にリアルタイム分析を行う。
- C. URL のカテゴリやリスクレベルに基づいてフィルタリングを行う。
- D. シグネチャを用いて不正な攻撃を検出・防止する。

**正解: B**

AMP(Advanced Malware Protection)は、ファイルを継続的に観測・記録し、マルウェア検知時に過去にさかのぼって感染経路を特定できる。A は通常のファイアウォール、C は URL フィルタリング、D は IPS の動作。

## mock1-74(5.2 ユーザの近くに置くスイッチのポート保護)

ラックに格納することができない、ユーザの近くに配置されるスイッチのポートを不正アクセスから保護するための対策として正しく述べられているものを2つ選べ。

- A. ルートガードを設定する。
- B. VLAN1 のアクセスポートに設定する。
- C. ポート認証を実装する。
- D. 未使用のポートを明示的にシャットダウンする。
- E. オートネゴシエーションを無効にする。

**正解: C、D**

ユーザから隔離できないスイッチでは、ポートの管理的シャットダウン、未作成の VLAN のアクセスポートにする、認証やアクセス制限の実装を行う。A は STP の既存構成を保護する機能、B は VLAN1 だと攻撃者に侵入される恐れがある、E は不正アクセス対策と無関係。

## mock1-85(5.1 ファイアウォールの役割)

ファイアウォールの役割について正しく述べられているものを2つ選べ。

- A. ステートフルインスペクションに基づいてパケットの許可・拒否を自動で判断する。
- B. パケットの内容を解析してウイルスやマルウェアを検出して自動でブロックする。
- C. セキュリティの保護がされていない外部ネットワークからセキュリティ保護された内部ネットワークへの通過を制御する。
- D. 内部ネットワークへ入ってくるすべてのパケットを拒否する。

**正解: A、C**

ファイアウォールは外部・内部・DMZ のゾーンに分けて通信をフィルタリングする。内部から外部へ送信した通信の戻りは許可する(ステートフルインスペクション)ため D は誤り。B は IPS の説明。

## mock1-42(5.9 GCMP を採用する規格)

暗号化方式に GCMP を採用しているワイヤレス LAN のセキュリティ規格として正しいものを1つ選べ。

- A. WEP
- B. WPA
- C. WPA2
- D. WPA3

**正解: D**

GCMP を採用しているのは WPA3。WPA2 では CCMP が採用されている。GCMP は CCMP と同様に AES を用いた暗号化方式だが、より高速でセキュリティが強化されている。

## mock1-68(5.10 WPA2 PSK の事前共有鍵のフォーマット)

ワイヤレス LAN コントローラの GUI で、WPA2 PSK を使用して事前共有鍵を設定する際に選択することができるフォーマットとして正しいものを2つ選べ。

- A. ASCII
- B. HEX
- C. UTF-8
- D. Base64
- E. Binary

**正解: A、B**

WLAN の詳細設定画面(Security > Layer 2 タブ)の PSK Format で、ASCII か HEX(16進数形式)を選択できる。

## mock1-94(5.9 事前共有鍵認証の認証方式)

WPA2 や WPA3 において、事前共有鍵認証を使用する認証方式の名称として正しいものを1つ選べ。

- A. エンタープライズ
- B. パーソナル
- C. EAP
- D. IEEE 802.1X

**正解: B**

事前共有鍵認証(PSK 認証)を使用するのは WPA2 パーソナル、WPA3 パーソナル。WPA2/WPA3 エンタープライズは IEEE 802.1X 認証を使用する。

## mock1-11(5.6 ACL の種類)

送信元 IP アドレスと宛先 IP アドレスを条件にパケットフィルタリングを行うことができる ACL の種類として正しいものを2つ選べ。

- A. 番号付き標準 ACL
- B. 番号付き拡張 ACL
- C. 名前付き標準 ACL
- D. 名前付き拡張 ACL

**正解: B、D**

標準 ACL は送信元アドレスを基にフィルタリングを行い、拡張 ACL は送信元 / 宛先アドレス、送信元 / 宛先ポート番号、プロトコルなどを基にフィルタリングを行う。番号付きと名前付きで動作に違いはない。

## mock1-32(5.6 ACL の説明)

ACL に関する説明として正しいものを1つ選べ。

- A. 1 つのインターフェイスにはインバウンドとアウトバウンドのどちらか片方のみ適用できる。
- B. 1 つのインターフェイスにいくつでも ACL を適用できる。
- C. フィルタリングの条件の指定にワイルドカードマスクを使用する。
- D. 内容があっていれば、どのような順序で設定しても問題ない。

**正解: C**

ACL はインバウンドとアウトバウンドにそれぞれ 1 つずつ適用でき、同じ方向に別の ACL を適用すると元の ACL が外される。フィルタリング条件は必ずワイルドカードマスクの書式で記載する。ACL は上から順に評価され、最初に一致したルールが適用されるため、記述順序に注意が必要。

## mock1-8(5.6 VTY用ACLと暗黙のdeny)

以下の図を参照してください。 Router1#show running-config ! interface GigabitEthernet0/0 ip address 172.20.0.254 255.255.255.0 duplex auto speed auto ! （省略） ! access-list 15 deny host 172.20.0.1 ! （省略） ! line vty 0 4 access-class 15 in password 7 070622424A login ! end PC01からルータへの TELNET を禁止し、それ以外すべての PC からの TELNET を許可するために上記のとおり ACL の設定を行いました。しかし、PC02 から ルータへ TELNET を実行したところ、接続が拒否されてしまいます。PC01 か らの TELNET は禁止しつつ、PC02 からの TELNET を許可するためにはどの設 定を行えばよいでしょうか。適切なものを 1 つ選択してください。

![図](figs/mock1-q08.png)

- A. ACL の 15 に permit any のエントリを追加する。
- B. ACL の 15 を削除し、deny を permit に変更して ACL を作成し直す。
- C. line vty 0 4 上で access-class 15 in を削除し、access-class 15 out に設定し直す。
- D. line vty 0 4 上で login を login local に変更する。

**正解: A**

第 5 章 ACL の問題です。作成された ACL には deny の条件のみが設定されてい るため、暗黙の deny の動作と合わせてすべての通信がブロックされます。PC01（172. 20.0.1/24）からの TELNET は禁止しつつ PC02 からの TELNET を許可するには、暗 黙の deny の前に permit any の条件を追加し、PC01 以外からの通信を許可します。 B. この設定を行うと、PC01 からの TELNET のみが許可されるため誤りです。 C. VTY アクセス制御では VTY ポートに入ってくる TELNET や SSH の通信を制御す るため、in で設定します。変更する必要はないため誤りです。 D. login local の設定はユーザアカウントを使用した認証方法に変更するコマンドのた め誤りです。 よって、A が正解となります。

## mock1-29(5.6 名前付き拡張ACLの順序と適用方向)

以下の図を参照してください。 PC01 から Web サーバに対する HTTP 通信のみをブロックする必要があるとし ます。この条件を満たす ACL を作成してルータに適用するには、どのコマンドを 設定すればよいでしょうか。正しいものを 1 つ選択してください。

![図](figs/mock1-q29.png)

- A. Router(config)#ip access-list extended WEBBLOCK Router(config-ext-nacl)#permit ip any any Router(config-ext-nacl)#deny tcp host 172.16.10.1 host 192.168.10.254 eq 80 Router(config-ext-nacl)#exit Router(config)#interface GigabitEthernet 0/1 Router(config-if)#ip access-group WEBBLOCK in
- B. Router(config)#ip access-list extended WEBBLOCK Router(config-ext-nacl)#permit ip any any Router(config-ext-nacl)#deny tcp host 172.16.10.1 host 192.168.10.254 eq 80 Router(config-ext-nacl)#exit Router(config)#interface GigabitEthernet 0/1 Router(config-if)#ip access-group WEBBLOCK out
- C. Router(config)#ip access-list extended WEBBLOCK Router(config-ext-nacl)#deny tcp host 192.168.10.254 host 172.16.10.1 eq 80 Router(config-ext-nacl)#exit Router(config)#interface GigabitEthernet 0/1 Router(config-if)#ip access-group WEBBLOCK in
- D. Router(config)#ip access-list extended WEBBLOCK Router(config-ext-nacl)#deny tcp host 172.16.10.1 host 192.168.10.254 eq 80 Router(config-ext-nacl)#permit ip any any Router(config-ext-nacl)#exit Router(config)#interface GigabitEthernet 0/1 Router(config-if)#ip access-group WEBBLOCK out

**正解: D**

第 5 章 ACL の問題です。どの選択肢も名前付き拡張 ACL で設定されています。 ACL は上の行から検索が行われ、当てはまると検索はストップするため、記述順序を間違 えると意図しない結果となりますので注意が必要です。ACL は複数行設定することがで きますが、必ず最後の行に「暗黙の deny」が自動で入るため、上の行で許可されていな い通信は必ず最後の暗黙の deny に該当して拒否となります。暗黙の deny を回避するた めには、名前付き拡張 ACL の場合は permit ip any any を最後に設定します。 A. ACL の 1 行目のエントリで permit ip any any を指定しているため、すべての通信 が許可対象となります。また、PC からの通信をブロックするにもかかわらず、Router1 の Gi0/1 のインバウンドで設定している点も誤りです。 B. 選択肢 A と同様、permit ip any any を 1 行目のエントリで作成しているため誤 りです。 C. deny のエントリしか作成されていないため、すべての通信が拒否対象となってしま います。また、選択肢 A 同様、Router1 の Gi0/1 のインバウンドで設定している点も誤 りです。 よって、D が正解となります。

## mock1-61(5.6 名前付き ACL への行の挿入)

以下の図を参照してください。 Router#show access-lists Extended IP access list SAMPLE_ACL 10 permit tcp 172.18.0.0 0.0.255.255 any eq www 20 permit tcp 172.18.0.0 0.0.255.255 any eq telnet 30 deny ip any any log 上記のように設定されている ACL に対して、HTTPS を追加で許可するコマンド として正しいものを 1 つ選択してください。

![図](figs/mock1-q61.png)

- A. Router(config)#ip access-list extended SAMPLE_ACL Router (config-ext-nacl)#35 permit tcp 172.18.0.0 0.0.255.255 any eq 443
- B. Router(config)#ip access-list extended SAMPLE_ACL Router (config-ext-nacl)#no 20 Router (config-ext-nacl)#20 permit tcp 172.18.0.0 0.0.255.255 any eq 443
- C. Router(config)#ip access-list extended SAMPLE_ACL Router (config-ext-nacl)#25 permit tcp 172.18.0.0 0.0.255.255 any eq 443
- D. Router(config)#no ip access-list extended SAMPLE_ACL Router(config)#ip access-list extended SAMPLE_ACL Router (config-ext-nacl)#10 permit tcp 172.18.0.0 0.0.255.255 any eq www Router (config-ext-nacl)#20 permit tcp 172.18.0.0 0.0.255.255 any eq 443 Router (config-ext-nacl)#30 deny ip any any log

**正解: C**

第 5 章 ACL の問題です。名前付き拡張 ACL を作成しています。名前付き ACL で はシーケンス番号を指定することで途中行の挿入・削除・変更が可能です。シーケンス番 号 30 ですべての通信を拒否するエントリを明示的に作成しているため、それよりも小さ いシーケンス番号を指定して HTTPS を許可するエントリを作成します。 A. シーケンス番号が 35 では、既存の deny ip any any log よりも優先度が低くなり、 HTTPS は許可されないため誤りです。 B. no 20 でシーケンス番号 20 のエントリを削除して再設定しています。元々許可さ れていた TELNET が許可されなくなるため誤りです。 D. ACL を一度削除して新規に作成し直しています。既存の ACL で許可されていた TELNET が許可されなくなるため誤りです。 よって、C が正解となります。
