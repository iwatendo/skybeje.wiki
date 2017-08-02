## WebRTCについて ##
 * Skybejeの土台となっているWebRTCという技術は
 * 多くのメジャーなサービス(Facebookメッセンジャー/Googleハングアウト/ Skype for Web等）で使用されており
 * 通信の暗号化や様々なセキュリティ対策がされています。
## WebRTCのセキュリティについて ##
* Skybejeは、[SkyWay](http://nttcom.github.io/skyway/)を利用してWebRTCを実現しています。
* WebRTCのセキュリティについての詳細は、以下のページを参照してください。
* [WebRTCではセキュリティをどう担保するのか](https://support.skyway.io/hc/ja/articles/236202207-WebRTC%E3%81%A7%E3%81%AF%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%82%92%E3%81%A9%E3%81%86%E6%8B%85%E4%BF%9D%E3%81%99%E3%82%8B%E3%81%AE%E3%81%8B)
* [WebRTCセキュリティレポート](http://webrtc-security.github.io/report_ja/)
## Skybejeのセキュリティについて ##
* Skybeje は全て、ブラウザ(Google Chrome)のサンドボックス内で動作します。
* ブラウザのセキュリティ対策により、ユーザー端末に対して不正なアクセスはできません。
* Skybejeはオープンソースであり、悪意あるプログラムが組み込まれていない事が確認できます。
* ホームインスタンス（及びクライアント）に接続するには、ランダムで生成されたURLが必要です。
* URLを知らない悪意ある第三者が接続できる可能性は、限りなく0に近いです。
* また、ホームインスタンス（及びクライアント）は起動する度にURLが変わります。
* これらの理由により、Skybejeは安全に利用可能です。
