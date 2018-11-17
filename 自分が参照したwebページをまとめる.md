# 目的
プログラミングの技術に関して調べたことをURLと共に備忘録として書き残す。

# 内容
## **GitHubに二段階認証を導入することで、プッシュができなくなる現象への対処法**
```
cat << EOF > ~/.netrc   
  machine github.com
  login <your-github-id>
  password <presonal-access-token>
EOF
```
### リンク
https://qiita.com/Asuforce/items/c2fa32e78d0d6fcf015d


## **マークダウンでコードブロックを表示する方法**  

三連バッククォート` ``` `をコードの前後に配置する。
### リンク
https://dev.classmethod.jp/tool/git/syntax-highlight-language-list/  

## **catコマンドでファイルに書き込む方法**
### リンク
https://hacknote.jp/archives/13756/