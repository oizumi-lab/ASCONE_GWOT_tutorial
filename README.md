# ASCONE チュートリアル: 最適輸送で「似ている」の構造を比べる

このリポジトリは、ASCONE のチュートリアルで使うノートブックとデータです。

**Gromov-Wasserstein 最適輸送 (GWOT)** という手法を使って、2人の人が持つ「色の似ている・似ていない」の
構造を比べます。データは、11人の実験参加者が 93 色のすべての色のペアについて、
似ている度合いを 8 段階で評価したものです。

GWOT や Python が初めての方でも、ノートブックの説明を読みながら上から順に実行していけば
進められるようになっています。

## 中身

| 場所 | 内容 |
| --- | --- |
| `scripts/common_tutorial1_GWOT_color.ipynb` | チュートリアル本体のノートブック |
| `data/color_data/` | 色の類似度データ (11人分) と色のラベル |

## 実行方法

### おすすめ: Google Colab で実行する

Google Colab を使えば、自分の PC に何もインストールせずにブラウザだけで実行できます。
ノートブックとデータは、自分の Google Drive の **マイドライブ直下の `ASCONE_GWOT_tutorial` フォルダ** に置いて使います。

**初回**

1. 次のリンクからノートブックを Google Colab で開きます。
   [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oizumi-lab/ASCONE_GWOT_tutorial/blob/main/scripts/common_tutorial1_GWOT_color.ipynb)
2. 上のセルから順に実行します。途中で Google Drive へのアクセスの許可を求められるので、許可してください。
3. マイドライブの直下に `ASCONE_GWOT_tutorial` フォルダが自動で作られ、ノートブックとデータが入ります。

**2回目以降**

Google Drive で `マイドライブ/ASCONE_GWOT_tutorial/scripts/common_tutorial1_GWOT_color.ipynb` を Google Colab で開いてください。
こちらのノートブックは、編集した内容がそのまま Google Drive に保存されます。
(初回にリンクから開いたノートブックは、編集しても自動では保存されません。)

### 自分の PC (ローカル環境) で実行する

自分の PC で実行する場合は、事前に Python の環境構築が必要です。
Python 環境の構築に慣れていない方は、Google Colab の利用をおすすめします。

このリポジトリでは [pyenv](https://github.com/pyenv/pyenv) (Python のバージョン管理) と
[Poetry](https://python-poetry.org/) (ライブラリの管理) を使います。
ライブラリのバージョンは Google Colab と同じものに揃えてあります。

```bash
git clone https://github.com/oizumi-lab/ASCONE_GWOT_tutorial.git
cd ASCONE_GWOT_tutorial
pyenv install 3.13.13       # Colab と同じ Python 3.13 をインストール
poetry env use "$(pyenv which python)"
poetry install              # 必要なライブラリをインストール
poetry run jupyter lab      # Jupyter を起動してノートブックを開く
```

データはリポジトリ内の `data/` から自動で読み込まれます。
VS Code を使う場合は、カーネルとして `.venv` を選択してください。

## 参考

- データと解析の詳細: [論文 (bioRxiv)](https://www.biorxiv.org/content/10.64898/2026.02.13.705699v1)
- 最適輸送のライブラリ: [POT: Python Optimal Transport](https://pythonot.github.io/)
