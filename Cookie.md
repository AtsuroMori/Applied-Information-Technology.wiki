1. Cookieを用いたシングルサインオンの仕組み
```mermaid
sequenceDiagram
    autonumber
    participant U as クライアント
    participant S as サーバ

    U->>S: ① ID・パスワードを送信
    S->>S: ② 認証成功・セッション生成
    S-->>U: ③ Set-Cookie: sessionId=ABC123
    U->>U: ④ Cookieを保存
    U->>S: ⑤ Cookie: sessionId=ABC123
    S->>S: ⑥ セッションIDからログイン状態を確認
    S-->>U: ⑦ ログイン済みの画面を返す
```
2. `ファーストパーティCookie`、`サードパーティCookie`

   項目 | ファーストパーティCookie | サードパーティCookie
   -- | -- | --
   Cookieの発行 | Webサーバ | Webサーバ
   Cookieの保存 | 利用者のブラウザ | 利用者のブラウザ
   閲覧サイトとの関係 | 同じサイト | 別のサイト
   主な用途 | ログイン状態・カート情報の保持 | サイトをまたいだ広告配信・行動分析
   プライバシーへの影響 | 比較的小さい | 複数サイト間の追跡につながる

   - それぞれの目的は以下
      - ファースト：同じサイトに再度ログイン情報を使用しなくてもログインできるようにするため
      - サード：複数サイトを横断した利用者の識別・追跡をすることで、利用者の興味・関心に合った広告を表示し、広告の効果を高めるため

3. Cookieのセキュリティ対策

   属性 | 目的 | 防ぎたいリスク
   -- | -- | --
   Secure | CookieをHTTPS通信でのみ送信する | HTTP通信によるCookieの盗聴
   HttpOnly | JavaScriptからCookieを読み取れないようにする | XSSによるCookieの窃取
   SameSite | 異なるサイトからのリクエストにCookieを送信する条件を制限する | CSRF（意図しないリクエストの送信）

