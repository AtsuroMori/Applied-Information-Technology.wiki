1. IDSとは
   
   不正な通信やサーバ内部の不審な動作を検知する仕組み。

2. IDSの種類

   | 比較項目 | NIDS（ネットワーク型IDS） | HIDS（ホスト型IDS） |
   |---|---|---|
   | **目的** | ネットワーク上の不正な通信を検知する | サーバ内部の不正な動作や変更を検知する |
   | **監視対象** | ネットワークを流れる通信パケット | サーバのファイル、ログ、プロセス、受信パケットなど |
   | **検知方法** | ・通信パケットを解析する<br>・既知の攻撃パターン（シグネチャ）と照合する<br>・通信量や通信パターンの異常を検知する | ・ファイルのハッシュ値を比較して改ざんを検知する<br>・OSやアプリケーションのログを解析する<br>・プロセスの不審な動作を監視する<br>・サーバが受信・処理する通信を解析する |

3. 正常な通信の流れ
```mermaid

flowchart TB
    U["① 利用者<br/>正常なリクエストを送信"]
    NET["② ネットワーク<br/>HTTP/HTTPS通信"]
    W["③ Webサーバ<br/>リクエストを処理"]
    F["④ サーバ内部<br/>ファイル・ログ・プロセスは正常"]
    N["NIDS<br/>ネットワーク通信を監視"]
    H["HIDS<br/>サーバ内部を監視"]

    U --> NET
    NET --> W
    W --> F

    N -.->|"通信を監視"| NET
    H -.->|"内部を監視"| F

    style N fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style H fill:#dcfce7,stroke:#16a34a,color:#166534
```

3. 攻撃を検知する際の通信の流れ
```mermaid

flowchart TB
    U["① 攻撃者<br/>不正なリクエストを送信"]
    NET["② ネットワーク<br/>HTTP/HTTPS通信"]
    W["③ Webサーバ<br/>リクエストを処理"]
    F["④ サーバ内部<br/>ファイル改ざん・不審なプロセス"]
    N["NIDS<br/>ネットワーク通信を監視"]
    H["HIDS<br/>サーバ内部を監視"]

    U --> NET
    NET --> W
    W -->|"攻撃が成功した場合"| F

    N -.->|"通信を監視<br/>不正な通信を検知"| NET
    H -.->|"内部を監視<br/>不正な動作を検知"| F

    style U fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style F fill:#fee2e2,stroke:#dc2626,color:#991b1b
    style N fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style H fill:#dcfce7,stroke:#16a34a,color:#166534
```