# OpenWrt／Debianの動作状況

Airターミナル6向けには、コミュニティによるOpenWrtやDebianの開発があります。このページは公開成果と検証状況の索引です。異なる機種やビルドへ結果をそのまま当てはめないでください。

| 対象 | 公開資料から確認できること | この資料だけでは分からないこと |
| --- | --- | --- |
| OpenWrt系・A775 | 公開ソースにA775、MediaTek MT6990を対象とする機種定義がある | OpenWrt本家への収録、各ビルドでのLAN・Wi-Fi・5Gの動作 |
| Debian 13系 | Airターミナル6向けの開発リポジトリが公開されている | 各イメージの導入可否と、起動後に利用できる機能の範囲 |

出典：[A775の機種定義（固定コミット）](https://github.com/hchyhchyxh/openwrt-air6/blob/7377abbb5106eeebefcfff6c38cdbff4e4b42af1/target/linux/mediatek/dts/mt6990-softbank-air6.dts) · [Debian13-Terminal6開発リポジトリ](https://github.com/Karin-Laboratory/Debian13-Terminal6)

## 検証結果を書き足すとき
- 型番、OS、ビルド番号またはコミット、試験日を記録する。
- OS起動、有線LANの通信、Wi-Fiの端末接続、5G通信を別々に判定する。起動だけ確認した段階では通信を「動作」としない。
- Wi-Fiでは、周波数帯とAP／クライアントの別も記録する。設定画面に項目があることと、通信成功は別に扱う。
- まだ試していなければ「未確認」、試して再現しなければ「不成功」と書く。

[目次に戻る](../README.md)
