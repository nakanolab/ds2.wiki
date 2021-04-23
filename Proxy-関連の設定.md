## Anaconda
Anaconda Prompt を立ち上げ、`notepad .condarc` と打ち、以下をペーストして保存。
```
ssl_verify: true
channels:
  - defaults
proxy_servers:
  http: http://wwwproxy.kanazawa-it.ac.jp:8080
  https: http://wwwproxy.kanazawa-it.ac.jp:8080
```

## pip 他
pip コマンドでパッケージを追加インストールしたり、Jupyter notebook の中からネットにアクセス（例えばオープンデータのダウンロードなど）をする必要がある場合には、あらかじめ Anaconda Prompt で
```
set http_proxy=http://wwwproxy.kanazawa-it.ac.jp:8080
set https_proxy=http://wwwproxy.kanazawa-it.ac.jp:8080
```
を打ってから該当コマンドを実行するとよい。Windows の環境変数の設定で変更することもできるが、副作用があるかもしれないので、ここではその都度上記コマンドを打つことを推奨する。また、場合によってはコマンドオプションで指定する必要があるかも知れない。
```
pip install --proxy http://wwwproxy.kanazawa-it.ac.jp:8080 package_name
```
この辺りは正直に言って、どれが正しくて今後も確実に使える方法なのかはよく分からない。

## Git
Git Bash を立ち上げ、以下を入力（設定はホームディレクトリの `.gitconfig` に保存される）。
```
git config --global http.proxy http://wwwproxy.kanazawa-it.ac.jp:8080
```
設定を取り消すには、
```
git config --global --unset http.proxy
```
とする。いったんリポジトリを `git clone` したあとは、そのリポジトリに `cd` した上で
```
git config http.proxy http://wwwproxy.kanazawa-it.ac.jp:8080
```
とすれば、そのリポジトリだけで有効な proxy 設定ができる（設定はリポジトリの `.git/config` に保存される）。
