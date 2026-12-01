# YAMAHA RTX840 と NTT αNX の共存設定

OCNバーチャルコネクト（MAP-E）によるインターネット接続と、NTTビジネスフォン αNX によるひかり電話を共存させるための設定例です。

本資料は、2026年11月25日に実施した実機検証に基づく非公式の技術資料です。

## 1. 検証環境

| 項目 | 内容 |
|---|---|
| 回線 | NTT西日本 フレッツ光 |
| 接続サービス | OCNバーチャルコネクト |
| IPv4 over IPv6 | MAP-E |
| ONU | GE-ONU |
| ルーター | YAMAHA RTX840 |
| ファームウェア | Rev.23.02.04 |
| ビジネスフォン | NTT αNX |
| IPv6接続方式 | DHCPv6-PD |
| 検証日 | 2026-11-25 |

## 2. 背景

従来使用していたルーターの老朽化に伴い、YAMAHA RTX840への交換を実施した。

当初は既存のネットワーク構成を維持し、αNXの下流にRTX840を設置した。

しかし、この構成ではIPv6通信が可能であるにもかかわらず、MAP-EによるIPv4通信が正常に成立しない現象が発生した。

MAP-EのCE IPv6アドレスに着目して調査を行ったが、安定した接続には至らなかった。

その後、NTTへの問い合わせを経て、RTX840をONUの直下に配置する構成へ変更した。

## 3. ネットワーク構成

### 変更前

```
GE-ONU
  |
NTT αNX
  |--- 電話機・FAX
  |
旧ルーター
  |
社内LAN
```

### 変更後

```
GE-ONU
  |
  | LAN2
  |
YAMAHA RTX840
  |
  |-- LAN1 Port 1 (VLAN1)
  |       |
  |     NTT αNX
  |       |
  |       +--- 電話機・FAX
  |
  +-- LAN1 Port 2, 3, 4 (VLAN4)
          |
          +--- 社内LAN
          +--- PC
          +--- ネットワークプリンター
          +--- 無線LANアクセスポイント
```

RTX840がインターネット接続を担当し、αNXを電話用機器として下流に収容する構成とした。

## 4. 設定方針

以下の機能を組み合わせて構成した。

- DHCPv6-PDクライアント
- DHCPv6-PDサーバー
- MAP-E（OCNバーチャルコネクト）
- ポートベースVLAN
- LANパススルー

### 物理ポートの割り当て

| インターフェース | VLAN | 用途 |
|---|---|---|
| LAN2 | - | GE-ONU接続 |
| LAN1 Port 1 | VLAN1 | αNX接続 |
| LAN1 Port 2 | VLAN4 | 社内LAN |
| LAN1 Port 3 | VLAN4 | 社内LAN |
| LAN1 Port 4 | VLAN4 | 社内LAN |

### IPv6プレフィックスの割り当て

| 用途 | プレフィックス長 |
|---|---|
| NTTからRTX840への委任 | /56 |
| RTX840からαNXへの委任 | /60 |
| 社内LAN | /64 |

回線から取得したIPv6プレフィックスを動的に利用するため、グローバルIPv6アドレスの手動固定は行っていない。

## 5. サンプルCONFIG

設定例は以下のファイルを参照。

[config_sample.txt](./config_sample.txt)

公開用CONFIGからは、認証情報、機器固有の情報、DHCP固定割当など、個別の環境に依存する情報を除去している。

実際に使用する際は、利用環境に合わせて設定を変更すること。

## 6. 動作確認

以下の項目について、実機で正常動作を確認した。

| 検証項目 | 結果 |
|---|---|
| IPv4インターネット接続 | OK |
| IPv6インターネット接続 | OK |
| MAP-Eトンネル接続 | OK |
| DHCPv6-PDによるαNXへのプレフィックス委任 | OK |
| 電話の発信 | OK |
| 電話の着信 | OK |
| FAX送信 | OK |
| FAX受信 | OK |
| 社内LAN接続 | OK |

αNXの内部設定は変更していない。

## 7. 注意点

αNXをRTX840に接続する際は、従来ONUに接続されていたαNX側の上流用インターフェースを使用すること。

誤ったインターフェースに接続した場合、物理リンクが確立していても、DHCPv6-PDによるプレフィックス委任や電話通信が成立しない場合がある。

RTX840の動作確認には、以下のコマンドが有用であった。

```text
show status lan1
show ipv6 address
show ipv6 route
show status ipv6 dhcp
show status tunnel 1
```

特に、`show status ipv6 dhcp` により、上流からのプレフィックス取得と下流機器へのプレフィックス委任の両方を確認できる。

## 8. 参考資料

- [ヤマハ公式：OCNバーチャルコネクト対応機能](https://www.rtpro.yamaha.co.jp/RT/docs/ocn_map_e/)
- [ヤマハ公式：ひかり電話アダプター設定例](https://network.yamaha.com/setting/router_firewall/ipv6/hikari_call_adapter)
- [RFC 7597 - Mapping of Address and Port with Encapsulation (MAP-E)](https://datatracker.ietf.org/doc/html/rfc7597)

## 9. 免責事項

本資料は実機検証に基づく非公式の設定例であり、ヤマハ株式会社、NTTおよびOCNによる公式資料ではない。

すべての機器構成、回線契約、ファームウェアにおける動作を保証するものではない。

設定を適用する際は、既存の設定ファイルをバックアップし、利用者自身の責任において実施すること。

本資料が、同様のネットワーク構成を検討する方の参考になれば幸いである。
