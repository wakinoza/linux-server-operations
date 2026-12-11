# Linux Server Operations

## 1. プロジェクト概要

自宅のVirtualBox環境にLinuxサーバーを構築し、設計・構築・運用・保守・障害対応までを実践するプロジェクトです。

Linuxの基本操作やコマンドの習得だけでなく、実際のサーバー運用を想定した手順書や障害対応記録を作成し、第三者が再現できる形で管理します。

現在はRocky Linuxをメインの検証環境として使用し、必要に応じてUbuntu Serverとの比較検証も行います。

## 2. 最終目標

Linuxサーバーの設計・構築・運用・保守を一通り経験し、実務で必要となる基礎能力を身につけることを目指します。

具体的には、以下の能力の習得を目標とします。

- Linuxサーバーの設計・構築
- ネットワークとセキュリティの設定
- サービスの稼働状況やログの確認
- CPU・メモリ・ディスクなどのリソース管理
- バックアップとリストア
- 障害の原因調査と復旧
- 運用作業の自動化
- 構築・運用手順の文書化と再現性の確保

## 3. 検証環境

| 項目               | 内容                      |
| ------------------ | ------------------------- |
| ホストOS           | Windows 11                |
| 仮想化ソフトウェア | Oracle VirtualBox         |
| 仮想マシン1        | Ubuntu Server 26.04.1 LTS |
| 仮想マシン2        | Rocky Linux 9.9           |

OSの詳細なバージョンや仮想マシンのリソース割り当てなどは、`docs/` 配下で管理します。

## 4. 現在の構成

現在はVirtualBox上に2台のLinux仮想マシンを構築しています。

今後の演習ではRocky Linuxをメイン環境として使用し、Linuxサーバーの構築・運用・保守に関する実践的な検証を進めます。

Ubuntu Serverについては既存の検証環境として維持し、必要に応じてディストリビューション間の管理方法や動作の違いを比較します。

### 4-1. 仮想マシン1：Ubuntu Server

| 項目             | 内容                             |
| ---------------- | -------------------------------- |
| OS               | Ubuntu Server 26.04.1 LTS        |
| リモート接続     | SSH                              |
| SSH認証          | 公開鍵認証                       |
| ファイアウォール | UFW                              |
| Webサーバー      | Nginx                            |
| Webアクセス      | ホストOSからのHTTPアクセスを確認 |

### 4-2. 仮想マシン2：Rocky Linux

| 項目             | 内容                        |
| ---------------- | --------------------------- |
| OS               | Rocky Linux 9.9             |
| ホスト名         | rocky-server                |
| 管理ユーザー     | rocky-admin                 |
| リモート接続     | SSH                         |
| パッケージ管理   | DNF / RPM                   |
| ネットワーク管理 | NetworkManager / nmcli      |
| ファイアウォール | firewalld（今後の検証対象） |
| セキュリティ機構 | SELinux（今後の検証対象）   |

### 4-3. ネットワーク構成

各仮想マシンは、VirtualBoxのNATとホストオンリーアダプターを使用します。

| 仮想マシン    | NAT側 | Host-only側     |
| ------------- | ----- | --------------- |
| Ubuntu Server | DHCP  | `192.168.56.10` |
| Rocky Linux   | DHCP  | `192.168.56.20` |

ホストOSのHost-onlyアダプターには`192.168.56.1`を設定しています。

## 5. 実施内容

### Ubuntu Server

- VirtualBoxによる仮想マシンの作成
- Ubuntu Serverのインストール
- SSHによるリモート接続
- SSH公開鍵認証の設定
- ユーザー・グループ・sudo権限の管理
- IPアドレスの確認・設定
- UFWによるファイアウォール設定
- NginxのインストールとWebページの公開
- ポートの待受状態とHTTP通信の確認

### Rocky Linux

- VirtualBoxによる仮想マシンの作成
- Rocky Linuxのインストール
- SSHによるリモート接続
- ユーザー・グループ・sudo権限の管理
- DNF / RPMによるパッケージ管理
- リポジトリとGPG署名の確認
- NetworkManagerによるネットワーク管理
- Host-onlyアダプターへの固定IPアドレス設定

※実施内容は、実際の検証結果に基づいて随時更新します。

## 6. ディレクトリ構成

```text
linux-server-operations/
├── .gitignore
├── README.md
├── docs/
    ├── architecture.md
    ├── network-design.md
    ├── server-design.md
    └── procedures/
        ├── dnf-update.md
        ├── dns-setup-check.md
        ├── network-static-ip-setup.md
        └── apt-update.md
```

| ディレクトリ・ファイル | 管理する内容     |
| ---------------------- | ---------------- |
| architecture.md        | システム構成設計 |
| network-design.md      | ネットワーク設計 |
| server-design.md       | サーバー設計     |
| procedures/            | 作業手順書       |
