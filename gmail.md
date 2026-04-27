# Gmail 設定

Gmail に関する設定手順をまとめます。

## メールルーティング設定

- 管理コンソール > [アプリ] > [Google Workspace] > [Gmail] > [ルーティング]
- 受信・送信メールの転送先や処理ルールを設定できる

## スパムフィルター設定

- 管理コンソール > [Gmail] > [スパム、フィッシング、マルウェア]
- 許可リスト・拒否リストの管理
- フィッシング対策の強化設定

## メール署名テンプレート

- 管理コンソール > [Gmail] > [コンプライアンス] > [追記]
- 全ユーザー共通のフッター署名を設定できる

## DKIM / SPF / DMARC 設定

### SPF
DNS に TXT レコードを追加する。
```
v=spf1 include:_spf.google.com ~all
```

### DKIM
1. 管理コンソール > [Gmail] > [メールの認証]
2. ドメインを選択して [新しいレコードを生成]
3. 表示された TXT レコードを DNS に追加
4. [認証を開始] をクリック

### DMARC
DNS に TXT レコードを追加する。
```
v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@example.com
```
