## HTTPS通信の概要
1. 接続：クライアントとサーバを接続する。
2. 認証・鍵共有：サーバを認証し、暗号鍵を確立する。
3. リクエスト：クライアントが暗号化した要求を送信する。
4. レスポンス：サーバが暗号化した結果を返す。


## 1. 接続
- 3ウェイハンドシェイク
   - ① SYN：`クライアント`が`サーバ`に接続を要求する
   - ② SYN + ACK：サーバが要求に応答し、自分の`シーケンス番号`を通知する
   - ③ ACK：`クライアント`が`サーバ`からの応答を確認したことを通知する

   ```mermaid
   sequenceDiagram
       autonumber
       participant B as クライアント
       participant S as サーバ（TCP 443番）
   
       B->>S: ① SYN
       S-->>B: ② SYN + ACK
       B->>S: ③ ACK
   
   ```


## 2. 認証・鍵共有
- TLSハンドシェイク

   ※TLS(`Transport Layer Security`)はSSL(`Secure Sockets Layer`)の後継（改良版）

   | 処理 | 目的 | 送信情報 |
   |---|---|---|
   | ① ClientHello | クライアントが対応可能な暗号方式などをサーバに通知する | ・対応する共通鍵暗号方式の候補<br>・鍵共有情報（公開鍵など）<br>・ランダム値 |
   | ② ServerHello | 使用する暗号方式などを決定し、クライアントに通知する | ・選択した共通鍵暗号方式<br>・鍵共有情報（公開鍵など）<br>・ランダム値 |
   | ③ サーバ：共通鍵を導出 | 通信の暗号化・復号に必要な鍵を導出する | ー |
   | ④ クライアント：共通鍵を導出 | 通信の暗号化・復号に必要な鍵を導出する | ー |
   | ⑤ Certificate | サーバが自身の身元を証明するため、サーバ証明書を送信する | ・サーバ証明書（サーバの公開鍵、ドメイン名、認証局の署名など）|
   | ⑥ CertificateVerify | サーバが証明書に対応する秘密鍵を保持していることを証明する | ・サーバの秘密鍵で作成した署名<br>・署名アルゴリズム |
   | ⑦ サーバ証明書と署名を検証 | クライアントがサーバの正当性を確認する | ー |
   | ⑧ Finished（サーバ） | サーバが、ここまでのハンドシェイク内容に基づく検証情報を送信する | ・ハンドシェイク内容から計算した検証データ |
   | ⑨ サーバ側のハンドシェイクを検証 | サーバから受信したFinishedの検証データを確認する | ー |
   | ⑩ Finished（クライアント） | クライアントが、ここまでのハンドシェイク内容に基づく検証情報を送信する | ・ハンドシェイク内容から計算した検証データ |
   | ⑪ クライアント側のハンドシェイクを検証 | クライアントから受信したFinishedの検証データを確認する | ー |

   ```mermaid
   sequenceDiagram
       autonumber
       participant C as クライアント
       participant S as サーバ

           C->>S:①ClientHello（暗号方式(共通鍵暗号方式)・鍵共有情報）
           S-->>C:②ServerHello（暗号方式(共通鍵暗号方式)・鍵共有情報）

           S->>S: ③共通鍵を導出
           C->>C: ④共通鍵を導出

       rect rgb(235,250,240)
           Note over C,S: ここから暗号化して送受信
           S-->>C: ⑤Certificate（サーバ証明書）
           S-->>C: ⑥CertificateVerify（サーバの署名）
           C->>C: ⑦サーバ証明書と署名を検証

           S-->>C: ⑧Finished
           C->>C: ⑨サーバ側のハンドシェイクを検証

           C->>S: ⑩Finished
           S->>S: ⑪クライアント側のハンドシェイクを検証
       end	

   ```
## 3. リクエスト
```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント
    participant S as サーバ

    C->>C: HTTPリクエストを共通鍵で暗号化
    C->>S: 暗号化したHTTPリクエストを送信
    S->>S: HTTPリクエストを共通鍵で復号
    S->>S: HTTPリクエストを処理
```
## 4.レスポンス
```mermaid
sequenceDiagram
    autonumber
    participant C as クライアント
    participant S as サーバ

    S->>S: HTTPレスポンスを生成
    S->>S: HTTPレスポンスを共通鍵で暗号化
    S-->>C: 暗号化したHTTPレスポンスを送信
    C->>C: HTTPレスポンスを共通鍵で復号
    C->>C: HTTPレスポンスを処理
```

## 補足：なぜ共通鍵を使うの？

- 高速に暗号化・復号できるから
