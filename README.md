# Multiplicity
多重性に関する勉強の備忘録

### 補足
- 勉強中の身ですので内容に誤りがある可能性があります
- 生成AIを使用しています
- 権利関係などに問題がある場合は　h2040052@gmail.com　までご連絡いただけますと幸いです
  
- 各種多重性の調整法について、FWERが制御できているかシミュレーションによって確認しています
- 理論的な説明はあまり記載していませんが、主に以下の文献を参考にしています
  - 土居 正明 (2015). 多重性制御の基礎理論(閉検定手順). 計量生物学, 36(Special_Issue_2), S99-S121.
  - 坂巻 顕太郎, 寒水 孝司, 濱﨑 俊光 (2019). 多重比較法(統計解析スタンダード). 朝倉書店.
  - 日本製薬工業協会 医薬品評価委員会 データサイエンス部会 2019年度タスクフォース4 臨床試験での多重性調整チーム (2020). [臨床試験における多重性の諸問題の現状と今後の課題について ―非統計家向け解説書―](https://www.jpma.or.jp/information/evaluation/results/allotment/pmct.html). Ver 1.0, 2020年6月.
- 参考にした規制当局関連文書は以下が主たるものになります
  - ICH (1998). [E9: Statistical Principles for Clinical Trials](https://www.ema.europa.eu/en/scientific-guidelines/ich-e9-statistical-principles-clinical-trials). ICH Harmonised Tripartite Guideline, 1998.
  - U.S. Food and Drug Administration, CDER, CBER (2022). [Multiple Endpoints in Clinical Trials: Guidance for Industry](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/multiple-endpoints-clinical-trials). 2022年10月(最終版).
  - CHMP (2017). Draft Guideline on Multiplicity Issues in Clinical Trials (草案). EMA/CHMP/44762/2017, 2017年3月.


## ファイル説明
------------------------------------
各ファイルの詳細

| フォルダ名 | 説明 |
|:-------|:-------|
|αエラーのインフレ確認|2つの評価項目があるシンプルな状況でFWERがインフレすることをシミュレーションで確認しています|
|FisherのLSD法|3群の場合と4群の場合でFisherのLSD法が(強い/弱い意味での)FWERを制御できるかをシミュレーションで確認しています|
|Holmの方法|プラセボを基準とした3群比較の状況で、Holmの方法がFWERを制御できることをシミュレーションで確認しています|
|固定順序法|プラセボを基準とした3群比較の状況で、固定順序法がFWERを制御できることをシミュレーションで確認しています|
|Hochberg手順|プラセボを基準とした3群比較の状況で、Hochbergの方法がFWERを制御できることをシミュレーションで確認しています|

