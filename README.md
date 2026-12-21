# LyricAnalysis（AI体験授業：歌詞データ分析）

高校生向けAI体験授業（1時間）用のGoogle Colabノートブック集です。  
著作権に配慮し、このリポジトリには **プログラムコードのみ** を公開しています。歌詞データ（CSV）はリポジトリには含めず、授業用に先生の Google ドライブから読み込みます。

## ノートブック一覧（ワンクリックでColab起動）

| ノートブック | 内容 | Google Colab |
| :--- | :--- | :---: |
| `01_好きなアーティストの歌詞分析.ipynb` | 【メイン】好きなアーティストの歌詞取得 → Word2Vec → 歌詞自動生成 | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/01_%E5%A5%BD%E3%81%8D%E3%81%AA%E3%82%A2%E3%83%BC%E3%83%86%E3%82%A3%E3%82%B9%E3%83%88%E3%81%AE%E6%AD%8C%E8%A9%9E%E5%88%86%E6%9E%90.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |
| `02_米津玄師何処へも行けない？.ipynb` | 【デモ・検証】「米津玄師どこにも行けない説」をWord2Vecで検証 | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/02_%E7%B1%B3%E6%B4%A5%E7%8E%84%E5%B8%AB%E4%BD%95%E5%87%A6%E3%81%B8%E3%82%82%E8%A1%8C%E3%81%91%E3%81%AA%E3%81%84%EF%BC%9F.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |
| `03_厨二病語録ジェネレーター＆文章変換.ipynb` | 【おまけ】厨二病語録の自動生成＆自分の文章を厨二病っぽく変換（データは自動で読み込み） | <a href="https://colab.research.google.com/github/umeharatakahito/-LyricAnalysis/blob/main/03_%E5%8E%A8%E4%BA%8C%E7%97%85%E8%AA%9E%E9%8C%B2%E3%82%B8%E3%82%A7%E3%83%8D%E3%83%AC%E3%83%BC%E3%82%BF%E3%83%BC%EF%BC%86%E6%96%87%E7%AB%A0%E5%A4%89%E6%8F%9B.ipynb" target="_blank" rel="noopener noreferrer"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Colab"></a> |

## 生徒のみなさんの進め方

1. 使いたいノートブックの **「Open in Colab」** ボタンを押す（コピー操作なしでそのまま実行できます）。
2. **`01_好きなアーティストの歌詞分析.ipynb`** では、一覧から好きなアーティストを選ぶだけで、**歌詞データの用意 → 言葉ベクトル（Word2Vec） → 歌詞自動生成** まで1本で体験できます。
   - ★印のアーティストは用意済みの歌詞データをダウンロードするので、すぐに始められます。
   - 一覧にないアーティストは、[歌ネット（uta-net.com）](https://www.uta-net.com/) でアーティストページのURLをコピーして入力すると、歌詞を取得します。
3. **`03_厨二病語録ジェネレーター＆文章変換.ipynb`** はデータのアップロード不要で、開いてすぐ遊べます。
4. 編集した内容を保存したい場合は、上部メニューの **「ファイル」→「ドライブにコピーを保存」** を押してください。

