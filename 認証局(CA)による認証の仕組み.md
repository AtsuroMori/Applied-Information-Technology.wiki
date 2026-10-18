## 1. シーケンス図

```mermaid

sequenceDiagram
    autonumber
    participant S as サーバ管理者
    participant CA as 認証局（CA）
    participant C as クライアント

    S->>CA: 証明書の発行を申請（公開鍵）
    CA->>CA: サーバの公開鍵に対して<br>CAの秘密鍵でデジタル署名を生成
    CA-->>CA: CAのデジタル署名付きサーバ証明書を発行
    S->>S: サーバ証明書とサーバの秘密鍵を設定
    S->>C: サーバ証明書を送付
    C->>C: CAの公開鍵を使ってサーバ証明書の正当性を確認
    Note over C: 証明書が正当ならTLS暗号化通信を開始


```