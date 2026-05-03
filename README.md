# devbase

Ubuntu 26.04 をベースにした、Packer + Vagrant 用の開発環境テンプレートです。
cloud-init（autoinstall）を利用し、再現性の高いVMイメージを構築できます。

---

## 🚀 特徴

* Ubuntu 26.04 (live-server) ベース
* Packer による自動ビルド
* cloud-init / autoinstall 対応
* VirtualBox + Vagrant で利用可能
* 最小構成 + 拡張しやすい設計

---

## 📁 ディレクトリ構成

```
repo/
├── packer/
│   └── src/
│       ├── ubuntu.pkr.hcl
│       ├── http/
│       │   ├── user-data
│       │   └── meta-data
│       └── scripts/
│
├── vagrant/
│   └── src/
│       └── Vagrantfile
│
├── .gitignore
└── README.md
```

---

## 🏗️ ビルド手順

### 1. ISO を用意

Ubuntu 26.04 live-server ISO をダウンロードし、任意の場所に配置します。
`ubuntu.pkr.hcl` の `iso_url` を環境に合わせて変更してください。

---

### 2. Packer 実行

```
cd packer/src
packer build -force ubuntu.pkr.hcl
```

---

### 3. BOX 作成

```
cd output-ubuntu
tar cvzf ubuntu-26.04.box ./*
```

---

### 4. Vagrant に登録

```
vagrant box add ubuntu-26.04 ./ubuntu-26.04.box
```

---

## ▶️ 使用方法

```
cd vagrant/src
vagrant init ubuntu-26.04
vagrant up
```

SSH接続：

```
vagrant ssh
```

---

## 🔐 セキュリティ方針

* ビルド時はパスワードログインを許可（初期構築・デバッグ用）
* 運用時は鍵認証へ移行することを前提

例（Vagrant provisionで適用）：

```
PasswordAuthentication no
PermitRootLogin no
```

---

## ⚙️ カスタマイズ

### パッケージ追加

`packer/src/http/user-data` の `packages` セクションに追加してください。

---

### 初期設定変更

以下は `user-data` で制御可能です：

* ユーザー設定
* SSH設定
* firewall（ufw）
* パッケージ

---

## 📝 注意

以下のファイルはGit管理しません：

```
packer/src/output-ubuntu/
packer/src/packer_cache/
*.box
*.iso
.vagrant/
.env
```

---

## 📌 今後の拡張

* Ansible provisioner追加
* CI/CDでの自動ビルド
* Vagrant Cloudへの公開
* マルチOS対応

---

## 📄 ライセンス

MIT（必要に応じて変更してください）

---

## 💬 補足

このリポジトリは「環境の再現性」を重視したテンプレートです。
開発用途を前提としており、本番環境では追加のセキュリティ設定を推奨します。
