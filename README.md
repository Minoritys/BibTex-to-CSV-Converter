# BibTeX to CSV Converter

`bib/` ディレクトリ配下にある複数の BibTeX (`.bib`) ファイルを読み込み、統合して CSV 形式で出力するツールです。タイトル（大文字小文字を区別しない）に基づいた重複排除機能も備えています。

## 前提条件

- Python 3.9 以上
- [uv](https://github.com/astral-sh/uv) (推奨されるパッケージマネージャー)

## セットアップ

このプロジェクトは `uv` を使用して管理されています。以下の手順で環境を構築できます。

```bash
# 依存関係のインストール
uv sync
```

## 使い方

Jupyter Notebook (`main.ipynb`) を使用して実行します。

1. `bib/` ディレクトリに変換したい `.bib` ファイルを配置します。
2. VS Code等で `main.ipynb`を開いてください。（Kernelはuvのvenvを使用してください）
3. `main.ipynb` 内のすべてのセルを実行します。
4. 統合され重複が排除された結果が `csv/integrated_bib.csv` に出力されます。

### 出力仕様と重複排除について

- **ファイルのエンコーディング**: 出力される CSV ファイルは UTF-8 (BOM付き) で保存されるため、Excel等で開いた際の文字化けを防ぎます。
- **重複排除の仕様**:
  - 全ての `.bib` ファイルのデータを読み込んだ後、`title` フィールドを取り出して小文字に変換し、前後の空白を除去した上で重複を確認します。
  - `title` フィールドが存在しないエントリの場合は、BibTeXの `ID` （キー）フィールドを基準に重複排除を行います。

## プロジェクト構造

- `bib/`: 入力となる BibTeX ファイルを格納するディレクトリ。
- `csv/`: 出力される CSV ファイルが格納されるディレクトリ。
- `main.ipynb`: メインの処理ロジックを含む Jupyter Notebook。
- `pyproject.toml` / `uv.lock`: プロジェクト設定と依存関係。

## 依存ライブラリ

- `bibtexparser`: BibTeX ファイルのパース用。
- `pandas`: データの統合、重複排除、CSV 出力用。
- `ipykernel`: Jupyter Notebook の実行用。
