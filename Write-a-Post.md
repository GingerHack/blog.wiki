# 記事の書き方

リポジトリをcloneして、`post/YYYY-MM-DD-slug`のような名前のブランチを切ってください。(`YYYY-MM-DD`はそれぞれ年・月・日、`slug`は記事の内容を要約した英単語を`-`でつないだ文字列)

記事は`_posts/`ディレクトリ以下に配置します。記事のファイル名は`YYYY-MM-DD-title.md`と、ブランチ名と対応するようにしてください。特に、`YYYY-MM-DD`の形式で日付から始まることはJekyllの制約上必須です。

記事のテンプレートです。

```markdown
---
title: ここにタイトルが入る
author: GitHubのアカウント名 (@は付けない)
category: カテゴリ
---

ここからMarkdownで書いていく。
```

記事を書いたら適当にpushしてPull Requestを作ってください。レビューの末マージします。

- - -

  - [カテゴリについて](About-Category) - カテゴリの決め方について書いてあります。