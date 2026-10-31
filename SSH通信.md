# SSH（Secure Shell）とは？
   ネットワークを経由して、別のコンピュータを安全に遠隔操作するためのプロトコル

# シーケンス図
   ```mermaid
   sequenceDiagram
    autonumber
    participant PC as 自分のPC（SSHクライアント）
    participant S as Linuxサーバ（SSHサーバ）

    PC->>S: SSH接続を要求
    PC<<->>S: 鍵交換・サーバ認証
    Note over PC,S: 暗号化通信を確立
    PC->>S: 利用者の認証情報を送信
    S-->>PC: 認証成功
    PC->>S: コマンドを送信（例：ls）
    S->>S: コマンドを実行
    S-->>PC: 実行結果を返す
```