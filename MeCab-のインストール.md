### Windows
1. https://taku910.github.io/mecab/ より mecab-0.996.exe をダウンロード
2. mecab-0.996.exe を実行（途中文字コードを選択する画面では UTF-8 を選ぶこと）
3. Anaconda Prompt を開き、`conda activate ds2` したあとで、`pip install mecab-python-windows` を実行

### Mac
(https://qiita.com/taroc/items/b9afd914432da08dafc8 より)

0. https://brew.sh/index_ja より Homebrew をインストール
1. ターミナルで `brew install mecab`, `brew install mecab-ipadic`, `brew install swig` を順に実行
2. ターミナルで `conda activate ds2` したあとで、`pip install mecab-python3` を実行

### Ubuntu
1. `sudo apt-get update`
2. `sudo apt-get install mecab libmecab-dev mecab-ipadic-utf8`
3. ターミナルで `conda activate ds2` したあとで、`pip install mecab-python3` を実行