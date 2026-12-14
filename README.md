# LyricAnalysis（AI体験授業：歌詞データ分析＆厨二病変換）

高校生向けAI体験授業（1時間）用のGoogle Colabノートブック集です。  
著作権に配慮し、このリポジトリには **プログラムコードのみ** を公開しています。保険用の歌詞データ（`data.zip`）は授業の Google Classroom からのみ配布します。

## ノートブック一覧（ワンクリックでColab起動）

| ノートブック | 内容 | Google Colab |
| :--- | :--- | :---: |
| `01_好きなアーティストの歌詞分析.ipynb` | 【メイン】好きなアーティストの歌詞取得 → Word2Vec → 歌詞自動生成（保険のdata.zip対応） | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/01_%E5%A5%BD%E3%81%8D%E3%81%AA%E3%82%A2%E3%83%BC%E3%83%86%E3%82%A3%E3%82%B9%E3%83%88%E3%81%AE%E6%AD%8C%E8%A9%9E%E5%88%86%E6%9E%90.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |
| `02_米津玄師何処へも行けない？.ipynb` | 【デモ・検証】「米津玄師どこにも行けない説」をWord2Vecで検証 | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/02_%E7%B1%B3%E6%B4%A5%E7%8E%84%E5%B8%AB%E4%BD%95%E5%87%A6%E3%81%B8%E3%82%82%E8%A1%8C%E3%81%91%E3%81%AA%E3%81%84%EF%BC%9F.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |
| `03_厨二病語録ジェネレーター＆文章変換.ipynb` | 【お楽しみ】厨二病語録の自動生成＆自分の文章を厨二病っぽく変換（データ不要） | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/03_%E5%8E%A8%E4%BA%8C%E7%97%85%E8%AA%9E%E9%8C%B2%E3%82%B8%E3%82%A7%E3%83%8D%E3%83%AC%E3%83%BC%E3%82%BF%E3%83%BC%EF%BC%86%E6%96%87%E7%AB%A0%E5%A4%89%E6%8F%9B.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |

## 生徒のみなさんの進め方

1. 使いたいノートブックの **「Open in Colab」** ボタンを押す（コピー操作なしでそのまま実行できます）。
2. **`01_好きなアーティストの歌詞分析.ipynb`** では、[歌ネット（uta-net.com）](https://www.uta-net.com/) で好きなアーティストのURLをコピーして入力するだけで、**歌詞取得 → 言葉ベクトル（Word2Vec） → 歌詞自動生成** まで1本で体験できます。
   - もしスクレイピングがうまくいかなかった場合は、Google Classroom から **`data.zip`** をダウンロードして、ノート内の **【保険ルート】** セルからアップロードしてください（解凍不要）。
3. **`03_厨二病語録ジェネレーター＆文章変換.ipynb`** は外部データ不要で、開いてすぐ遊べます。
4. 編集した内容を保存したい場合は、上部メニューの **「ファイル」→「ドライブにコピーを保存」** を押してください。

## 教員・運営向けの事前準備

1. Googleドライブの `楽曲分析` フォルダ内にある **`csv` フォルダ** と **`wk` フォルダ** をまとめてZIP圧縮し、`data.zip` として Google Classroom に添付します（スクレイピング失敗時の保険および `02_米津玄師` 用）。
2. Classroom のお知らせ・資料に、このページの **「Open in Colab」** リンクを貼っておけば、生徒はワンクリックで授業を始められます。
