# NIBB GITC 2025 春 NGS解析入門

基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2025年2月 NGS解析入門

「NGS解析入門」

[公式HP@NIBB](https://www.nibb.ac.jp/gitc/2024-2nd/)

## 聴講参加のための環境構築について

* [[聴講環境の構築|support]] 

## 宿題

参加者の皆さんは以下の宿題を終わらせてトレーニングコースにのぞんで下さい。

* [[宿題|homework]] 

## 日程

* [[Program|program]] 

## 講義資料 

カラー版PDF(正常に表示されない場合はダウンロードしてご覧ください)
#### 2/4分
* [[演習環境への移動|https://github.com/nibb-unix/gitc202502-unix/blob/main/documents/%E6%BC%94%E7%BF%92%E7%92%B0%E5%A2%83%E3%81%B8%E3%81%AE%E7%A7%BB%E5%8B%95.pdf]] (聴講生の方は1日目開始前までに必ず目を通してください。)
* [[GITC概要|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/0_intro.pdf]]
* [[UNIX基本コマンド|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/1_unix.pdf]]
* [[R入門|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/2_R.pdf]]
* [[統計学入門|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/3_statistics.pdf]]
  * 2025/02/04 15:20 資料の一部(P.38)を修正しました。 [[Errata|Errata]]
  
#### 2/5分
* [[NGS基本データフォーマット|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/4_format.pdf]]
* [[クオリティコントロールとNGS基本ツール|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/5_ngs.pdf]]
* [[エディタとスクリプト|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/6_editor.pdf]]
* [[UNIXによるテキストファイル処理|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/7_text.pdf]]
* [[AI解析入門|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/8_AI.pdf]] (宿題もご確認ください)
  * [alexnet.ipynb](https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/alexnet.ipynb) 演習で使用するファイル 詳細は[宿題](https://github.com/nibb-unix/gitc202502-unix/wiki/homework#ai解析入門に関する宿題)をご覧ください
* [[おわりに|https://github.com/nibb-unix/gitc202502-unix/blob/main/textbook/9_closing.pdf]]

#### 講義資料補足
* [[macOSにおけるhomebrewの使い方|https://github.com/nibb-unix/gitc202502-unix/blob/main/documents/brew.pdf]]
* [[ジョブ管理システムを介したジョブの実行|]]

#### 講義資料、サンプルデータおよびZoomでの配信についての注意事項
* 使用する講義資料、サンプルデータおよび配信の著作権は基礎生物学研究所に帰属します。引用等のお問い合わせは内山准教授まで (uchiyama＠nibb.ac.jp：＠は半角に)
* 使用する講義資料、サンプルデータおよび配信は個人的な使用範囲内でお使いいただけますが、営利目的での使用、複製、加工、転載、販売、再配布は一切禁止致します。
* ダウンロードした講義資料、サンプルデータおよび配信に関連して参加者に直接的または間接的に発生する一切の損害（ハードウェア、ソフトウェアの破損、不具合等を含む。また、通常損害、特別損害、結果損害を問わない）および第三者からなされる請求について、基礎生物学研究所はその責任を一切負いません。

## 演習問題
* [[Exercise|Exercise]]

## サンプルデータ

* [[サンプルデータ|https://www.nibb.ac.jp/gitc/dataset/gitc202502.html]]

## よくある質問
* [[FAQ|FAQ]]

## Errata
* [[Errata|Errata]]

## アンケート
* [受講生の方](https://forms.gle/va3gbsoV6V1qVtKZ9)
* [聴講生の方](https://forms.gle/FGFzVveK88H2QyD27)

## Web links

#### 計算科学研究センター
- [RCCSホームページ](https://ccportal.ims.ac.jp/)

#### R
- [R home](http://cran.r-project.org/)
    - R本家サイト
- [R japanese Wiki](http://www.okadajp.org/RWiki/)
    - R日本語Wiki
- [Try R](http://tryr.codeschool.com/levels/1/challenges/3)
    - R自習サイト（予習におすすめ）

#### 次世代シーケンサー解析コマンド
- [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
    - ショートリードのリファレンスデータへのマッピング
- [samtools](http://www.htslib.org)
    - マッピング結果ファイルの処理
- [HTSeq](http://htseq.readthedocs.io/en/release_0.9.1/)
    - マッピング結果を領域ごとにカウント
- [Seqkit](https://github.com/shenwei356/seqkit)
    - 高速 FASTA/FASTQ 操作ツール
- [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
    - シーケンスのクオリティチェックツール
- [Cutadapt](https://cutadapt.readthedocs.io/en/stable/index.html)
    - アダプター配列を除去するツール


## 参考図書

自習による発展学習の参考に。

- [入門UNIXシェルプログラミング](http://www.sbcr.jp/products/4797321946.html)
    - 高度なシェルスクリプト作成を目指す方に
- [Rによる統計解析](https://www.ohmsha.co.jp/book/9784274067570/)
    - インストールから実際の解析まで
- [Rの基礎とプログラミング技法](https://www.maruzen-publishing.co.jp/item/b294191.html)
    - Rプログラミングの基礎からパッケージ作成法まで
- [改訂版RNA-Seqデータ解析　WETラボのための超鉄板レシピ](https://www.yodosha.co.jp/yodobook/book/9784758122672/)
    - ヒトから非モデル生物まで　公共データの活用も充実  2023年9月発行
- [次世代シークエンサーＤＲＹ解析教本 改訂第2版](https://gakken-mesh.jp/book/detail/9784780909838.html)
    - Macを使った解析の基本、Mac購入から設定等の情報も 2019年に全面改訂された
- [バイオサイエンスの統計学　正しく活用するための実践理論](https://www.nankodo.co.jp/g/g9784524220366/)
    - 発行年月は古いですが、統計の基礎や検定の選び方について充実した教科書。分散を計算する際にn-1を使う証明も丁寧に記載されています。
- [実験計画と分散分析のはなし【改訂版】](https://www.juse-p.co.jp/products/view/452)
    - こちらも発行年月は古いですが、実験計画法の入門書として簡単に概念を掴める良書。この本から次に本格的な実験計画法の教科書にステップアップしてください。