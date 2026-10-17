```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント
    participant D as DNSキャッシュサーバ
    participant R as ルートDNSサーバ
    participant J as .jp DNSサーバ
    participant A as example.co.jp 権威DNSサーバ
    participant X as 攻撃者

    C->>D: www.example.co.jp のIPアドレスは？<br/>宛先UDPポート：53
    Note over D: キャッシュなし<br/>外部DNSサーバへ問い合わせる

    Note over D: 1回目：送信元ポート50000を選択<br/>トランザクションID：1001
    D->>R: 問合せ<br/>50000 → 53、ID=1001
    R-->>D: .jp DNSサーバを案内<br/>53 → 50000、ID=1001

    Note over D: 2回目：送信元ポート51000を選択<br/>トランザクションID：2002
    D->>J: 問合せ<br/>51000 → 53、ID=2002
    J-->>D: example.co.jp の権威DNSサーバを案内<br/>53 → 51000、ID=2002

    Note over D: 3回目：送信元ポート52000を選択<br/>トランザクションID：3003
    D->>A: 問合せ<br/>52000 → 53、ID=3003

    Note over X: 送信元ポート番号とIDを知らないため<br/>偽応答の宛先などを推測する必要がある
    X-->>D: 偽応答を送信<br/>宛先ポート50000、ID=3003<br/>偽IP：203.0.113.66
    Note over D: 宛先ポートが不一致<br/>偽応答を採用しない

    A-->>D: 正規応答<br/>53 → 52000、ID=3003<br/>正規IP：192.0.2.10

    Note over D: 正規応答を受け付けてキャッシュに保存
    D-->>C: 正規IP：192.0.2.10
```