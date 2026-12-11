# Rocky Linux 9.9：NATネットワーク・DNS疎通確認

## 1. 目的

VirtualBox上のRocky Linux 9.9から、NATネットワークを経由してインターネットに接続できること、およびDNSによる名前解決が正常に動作することを確認します。

## 2. ネットワーク構成

| 項目 | 設定値 |
|---|---|
| 仮想マシン | Rocky Linux 9.9 |
| ネットワーク方式 | NAT |
| インターフェース | enp0s3 |
| IPアドレス | 10.0.2.15/24 |
| デフォルトゲートウェイ | 10.0.2.2 |
| DNSサーバー | 10.0.2.3 |

## 3. 検証手順

### 3.1 ネットワークインターフェースの確認

```bash
ip addr
```

IPアドレスやネットワークインターフェースの状態を確認します。

確認項目：
- `enp0s3` が存在すること
- インターフェースの状態が `UP` であること
- NAT側のIPアドレスが `10.0.2.15/24` であること

### 3.2 ルーティングテーブルの確認

```bash
ip route
```

通信先に応じたパケットの送信経路を確認します。

確認項目：
- デフォルトゲートウェイが `10.0.2.2` であること
- デフォルトルートが `enp0s3` に設定されていること

### 3.3 NetworkManagerの接続状態確認

```bash
nmcli device status
```

NetworkManagerがネットワークインターフェースを管理していることを確認します。

確認項目：
- `enp0s3` の状態が `connected` であること

### 3.4 NATゲートウェイへの疎通確認

```bash
ping -c 4 10.0.2.2
```

VirtualBoxのNATゲートウェイまで通信できることを確認します。

確認項目：
- 4パケット送信・受信
- パケット損失が0%

### 3.5 インターネットへの疎通確認

```bash
ping -c 4 1.1.1.1
```

IPアドレスを直接指定し、外部ネットワークと通信できることを確認します。

確認項目：
- 4パケット送信・受信
- パケット損失が0%

※この検証ではDNSを使用しないため、DNSの状態と切り離して外部通信を確認できます。

### 3.6 DNS設定の確認

```bash
cat /etc/resolv.conf
```

DNSサーバーの設定を確認します。

```bash
nmcli device show enp0s3 | grep DNS
```

NetworkManagerが認識しているDNSサーバーも確認します。

確認結果：

```text
nameserver 10.0.2.3
```

`/etc/resolv.conf` はNetworkManagerによって生成されていました。

### 3.7 DNSサーバーへの直接問い合わせ

`dig` コマンドを使用して、DNSサーバーへ直接問い合わせます。

未インストールの場合：

```bash
sudo dnf install bind-utils -y
```

VirtualBoxのNAT DNSプロキシへの問い合わせ：

```bash
dig @10.0.2.3 example.com A +time=3 +tries=1
```

外部DNSサーバーへの問い合わせ：

```bash
dig @1.1.1.1 example.com A +time=3 +tries=1
```

確認項目：
- `status: NOERROR` が返ること
- ANSWER SECTIONにIPアドレスが表示されること

主なDNS応答コード：

| 応答コード | 意味 |
|---|---|
| NOERROR | 問い合わせ成功 |
| NXDOMAIN | 問い合わせたドメイン名が存在しない |
| SERVFAIL | DNSサーバー側で名前解決に失敗 |
| REFUSED | DNSサーバーが問い合わせを拒否 |

### 3.8 OS標準の名前解決確認

```bash
getent hosts example.com
getent hosts google.com
```

`getent` を使用して、OS標準の名前解決機能（NSS）を経由した名前解決を確認します。

IPアドレスが表示されれば、OSの名前解決が成功しています。

### 3.9 HTTP通信の確認

```bash
curl -I http://rockylinux.org
```

HTTPヘッダーだけを取得し、Webサーバーとの通信を確認します。

今回の検証結果：

```text
HTTP/1.1 308 Permanent Redirect
Location: https://rockylinux.org/
```

HTTPからHTTPSへのリダイレクト応答を確認しました。これは通信失敗ではありません。

## 4. 検証結果

| 検証項目 | 結果 |
|---|---|
| NATインターフェース | 正常 |
| IPアドレス取得 | 正常 |
| デフォルトルート | 正常 |
| NetworkManager | 正常 |
| NATゲートウェイへのPing | 成功 |
| 外部IPアドレスへのPing | 成功 |
| DNS設定 | 正常 |
| NAT DNSプロキシへの問い合わせ | example.comで成功 |
| 外部DNSへの問い合わせ | example.comで成功 |
| OS標準の名前解決 | 成功 |
| HTTP通信 | 成功（308リダイレクト） |

## 5. 検証で理解したこと

- IPアドレスを直接指定した通信と、ドメイン名を使用する通信は異なる。
- Pingが成功しても、DNSによる名前解決が成功するとは限らない。
- DNSサーバーの設定が存在することと、実際に名前解決できることは別である。
- `dig` はDNSサーバーへの直接問い合わせ、`getent` はOS標準の名前解決を確認するために使用する。
- `curl` を使うことで、アプリケーションからのHTTP通信も検証できる。
- `/etc/resolv.conf` はNetworkManagerによって生成されていたため、DNS設定を変更する際はNetworkManager側の設定も考慮する必要がある。

