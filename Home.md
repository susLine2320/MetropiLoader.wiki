# MetropiLoader `v2.02` リファレンス
このプラグインを使用した場合のリファレンスをここに示します。

## 参考文献
- [メトロ総合プラグイン](http://www.nozomi.vc/71_ats/metro2/index.htm)（高橋うさお様）
- [小田急線向けATSプラグイン](https://souko.weebly.com/oer-pi-distribution.html)（oer-meel様）

両者にはこの場をお借りして深く感謝いたします。

## 使用できる保安装置
- D-ATS-P（小田急線PI）
- OM-ATS（小田急TASC未搭載車のみ・小田急線PI、メトロPI双方）
- CS-ATC（メトロPI）

です。ATS-Sも（要望次第では）~~検討するかもしれません~~`v2.02`よりメトロ総合プラグイン付属の各種ATSが利用可能です。

### D-ATS-P
小田急線内で使用されている保安装置です。導入にあたっての詳細は[小田急線向けATSプラグイン](https://souko.weebly.com/d-ats-p.html)をご覧ください。

### OM-ATS
小田急線内でかつて使用されていた保安装置です。このプラグインではメトロ総合プラグインに搭載のものと、小田急線向けPIに搭載のもの双方を利用できます。前者は[弊サイトに解説を掲載しています](https://github.com/susLine2320/metropiloader/wiki/OMATS)。後者は[小田急線向けATSプラグイン](https://souko.weebly.com/om-ats.html)をご覧ください。

信号以外の機能（例えば`9`番地上子による速度制限）などは、小田急線向けPIのものを使用中に使用することもできます。双方の信号用地上子を混在させることは避けてください。

### CS-ATC
メトロ線・JR線内で使用されている保安装置です。導入にあたっての詳細は[メトロ総合プラグイン](http://www.nozomi.vc/71_ats/metro2/index.htm)をご覧ください。

## 使用できる運転支援装置
- ATO/TASC（[bve-autopilotプラグイン（メトロ対応）](https://github.com/susLine2320/bve-autopilot-S)・メトロ線、JR線用）
- 小田急TASC（小田急線PI）

です。EB装置（JR線内）も検討するかもしれません。

### ATO/TASC
メトロ線・JR線内用のATO/TASC車上装置です。導入にあたっての詳細は[bve-autopilotプラグイン Wiki](https://github.com/magicant/bve-autopilot/wiki)をご覧ください。

### 小田急TASC
導入にあたっての詳細は[小田急線向けATSプラグイン](https://souko.weebly.com/tasc-ato.html)をご覧ください。なお、**メトロ線・JR線内では無効化されますので、こちらのページの「ATO」部分は関係ありません。**

## 保安装置以外の機能
両者の機能が入り混じっており、煩雑なので[弊サイトで解説します](https://github.com/susLine2320/MetropiLoader/wiki/%E4%B8%80%E8%88%AC%E6%A9%9F%E8%83%BD%E3%81%AE%E8%A7%A3%E8%AA%AC)。
