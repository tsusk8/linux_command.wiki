```
# Descending order (most accessed first)
# awk '{print $1}' /home/admin/access.log|sort|uniq -c|sort -r|head


# Ascending (in order of least access)
# awk '{print $1}' /home/admin/access.log|sort|uniq -c|sort -n|head

```

```
66.249.73.135 - - [20/May/2015:21:05:00 +0000] "GET /index.php HTTP/1.1" 200 32352 "-" "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"
180.76.6.56 - - [20/May/2015:21:05:56 +0000] "GET /index.php HTTP/1.1" 200 - "-" "Mozilla/5.0 (Windows NT 5.1; rv:6.0.2) Gecko/20100101 Firefox/6.0.2"
46.105.14.53 - - [20/May/2015:21:05:15 +0000] "GET /index.php HTTP/1.1" 200 14872 "-" "UniversalFeedParser/4.2-pre-314-svn +http://feedparser.org/"
```

まず、awk '{print $1}' /home/admin/access.logを行い、各行の1番目を標準出力します。
今回のケースだと、下記を取得します

```
66.249.73.135
180.76.6.56
46.105.14.53
```

awk '{print $1}' /home/admin/access.log: まず、AWKコマンドを使用してアクセスログファイルから各行の1番目のフィールド（IPアドレス）を抽出します。

sort: sortコマンドは、抽出されたIPアドレスを昇順でソートします。

uniq -c: uniqコマンドは重複した行を削除しますが、-cオプションを使用すると各行の重複回数も表示します。つまり、同じIPアドレスが何回出現したかをカウントします。

sort -n: カウントされた回数に基づいて、数値でソートします。これにより、IPアドレスが頻度の高い順に表示されます。

head: 最初のいくつかの行（デフォルトでは10行）を表示します。ここでは頻度の高いIPアドレストップを表示するために使用されます。