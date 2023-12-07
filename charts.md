# new-table

新規テーブルの作成方法




# Markdown-Cheatsheet

これは、クイックリファレンスとショーケースとして意図されています。より完全な情報については、[John Gruberの元の仕様](http://daringfireball.net/projects/markdown/)と[Github風味のMarkdown情報ページ](http://github.github.com/github-flavored-markdown/)を参照してください。

## ヘッダー

```
# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------
```

# H1

## H2

### H3

#### H4

##### H5

###### H6

または、H1 と H2 の場合は、下線付きのスタイルです。

# [](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#alt-h1)Alt-H1

## [](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#alt-h2)Alt-H2

## [](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#emphasis)強調

```
Emphasis, aka italics, with *asterisks* or _underscores_.

Strong emphasis, aka bold, with **asterisks** or __underscores__.

Combined emphasis with **asterisks and _underscores_**.

Strikethrough uses two tildes. ~~Scratch this.~~
```

強調、別名イタリック体、_アスタリスク_または_アンダースコア_付き。

ア**スタリスク**または**アンダースコア**を使用した強い強調、別名太字。

**強調とアスタリスクおよび_アンダースコア_**の組み合わせ。

取り消し線は 2 つのチルダを使用します。~これを引っ掻きます。~

## [](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet#lists)リスト

(この例では、先頭と末尾のスペースがドットで示されています:⋅)

```
1. First ordered list item
2. Another item
⋅⋅* Unordered sub-list. 
1. Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
4. And another item.

⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To have a line break without a paragraph, you will need to use two trailing spaces.⋅⋅
⋅⋅⋅Note that this line is separate, but within the same paragraph.⋅⋅
⋅⋅⋅(This is contrary to the typical GFM line break behaviour, where trailing spaces are not required.)

* Unordered list can use asterisks
- Or minuses
+ Or pluses
```

1.  最初の順序付きリスト項目
2.  別のアイテム

-   順序付けされていないサブリスト。

1.  実際の数字は重要ではなく、数字であるだけです
    
2.  順序付きサブリスト
    
3.  そしてもう一つ。
    
    リスト項目内に段落を適切にインデントすることができます。上記の空白行と先頭のスペース (少なくとも 1 つですが、ここでは 3 つを使用して生の Markdown を揃えます)。
    
    段落なしで改行するには、末尾に 2 つのスペースを使用する必要があります。  
    この行は別ですが、同じ段落内にあることに注意してください。  
    (これは、末尾にスペースが必要ない典型的なGFMの改行動作とは逆です。
    

-   順序なしリストではアスタリスクを使用できます

-   またはマイナス

-   またはプラス

## リンクス

リンクを作成するには、2 つの方法があります。

```
[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

URLs and URLs in angle brackets will automatically get turned into links. 
http://www.example.com or <http://www.example.com> and sometimes 
example.com (but not on Github, for example).

[arbitrary case-insensitive reference text]: https://www.mozilla.org
[1]: http://slashdot.org
[link text itself]: http://www.reddit.com
```

[私はインラインスタイルのリンクです](https://www.google.com)

[私はタイトル付きのインラインスタイルのリンクです](https://www.google.com "Google's Homepage")

[私は参照スタイルのリンクです](https://www.mozilla.org)

[リポジトリファイルへの相対参照です](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet../blob/master/LICENSE)

[参照スタイルのリンク定義には番号を使用できます](http://slashdot.org)

または、空のままにして、[リンクテキスト自体](http://www.reddit.com)を使用します。

山括弧で囲まれたURLとURLは、自動的にリンクに変換されます。[http://www.example.com](http://www.example.com) や [http://www.example.com](http://www.example.com)、時には example.com (ただし、Github などでは除く)。

参照リンクが後で続くことができることを示すテキスト。

## 画像

```
Here's our logo (hover to see the title text):

Inline-style: 
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

Reference-style: 
![alt text][logo]

[logo]: https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2"
```


インラインスタイル:![代替テキスト](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

参照スタイル:![代替テキスト](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 2")

## コードと構文の強調表示

コード ブロックは Markdown 仕様の一部ですが、構文の強調表示はそうではありません。しかし、Github や _Markdown Here_ など、多くのレンダラーは構文の強調表示をサポートしています。サポートされている言語と、それらの言語名をどのように記述するかは、レンダラーごとに異なります。_Markdown Here_ は、数十の言語 (および差分や HTTP ヘッダーなど、実際には言語ではない言語) の強調表示をサポートしています。

```
Inline `code` has `back-ticks around` it.
```

インラインにはそれがあります。`code``back-ticks around`

コードブロックは、3 つのバッククォート を持つ行で囲まれるか、4 つのスペースでインデントされます。私は、フェンスで囲まれたコードブロックのみを使用することをお勧めします -- それらはより簡単で、構文の強調表示をサポートするだけです。` ``` `

````
```javascript
var s = "JavaScript syntax highlighting";
alert(s);
```
 
```python
s = "Python syntax highlighting"
print s
```

```
No language indicated, so no syntax highlighting in Markdown Here (varies on Github). 
But let's throw in a <b>tag</b>.
```

## 脚注

脚注は Markdown のコア仕様には含まれていませんが、[GFM でサポートされています](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#footnotes)。

```
Here is a simple footnote[^1].

A footnote can also have multiple lines[^2].  

You can also use words, to fit your writing style more closely[^note].

[^1]: My reference.
[^2]: Every new line should be prefixed with 2 spaces.  
  This allows you to have a footnote with multiple lines.
[^note]:
    Named footnotes will still render with numbers instead of the text but allow easier identification and linking.  
    This footnote also has been made with a different syntax using 4 spaces for new lines.
```


## テーブル

テーブルは Markdown のコア仕様には含まれていませんが、GFM の一部であり、_Markdown Here_ でサポートされています。これらは、電子メールに表を追加する簡単な方法であり、そうでなければ別のアプリケーションからコピー&ペーストする必要があるタスクです。

```
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
The outer pipes (|) are optional, and you don't need to make the 
raw Markdown line up prettily. You can also use inline Markdown.

Markdown | Less | Pretty
--- | --- | ---
*Still* | `renders` | **nicely**
1 | 2 | 3
```

コロンを使用して列を揃えることができます。

| テーブル | アール | 涼しい |
| --- | :-: | --: |
| 列3は | 右揃え | 1600ドル |
| 列2は | 中心 | 12ドル |
| ゼブラストライプ | すっきりしている | 1ドル |

各ヘッダー セルを区切るダッシュは少なくとも 3 つ必要です。外側のパイプ (|) は省略可能であり、生の Markdown をきれいに並べる必要はありません。インライン Markdown を使用することもできます。

| 値下げ | レス | かなり |
| --- | --- | --- |
| _それでもなお_ | `renders` | **しっくり** |
| 1 | 2 | 3 |

## ブロッククォート

```
> Blockquotes are very handy in email to emulate reply text.
> This line is part of the same quote.

Quote break.

> This is a very long line that will still be quoted properly when it wraps. Oh boy let's keep writing to make sure this is long enough to actually wrap for everyone. Oh, you can *put* **Markdown** into a blockquote. 
```

> ブロッククォートは、返信テキストをエミュレートするために電子メールで非常に便利です。 この行は、同じ引用符の一部です。

クォートブレイク。

> これは非常に長い行ですが、折り返すときに適切に引用符で囲まれます。ああ、これが実際にみんなのために包むのに十分な長さであることを確認するために書き続けましょう。ああ、**Markdown**_を_ブロッククォートに入れることができます。

## インライン HTML

Markdownで生のHTMLを使用することもでき、ほとんどの場合、かなりうまく機能します。

```
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em>tags</em>.</dd>
</dl>
```

定義一覧

人々が時々使用するものです。

HTML でのマークダウン

\*非常に\*\*うまく機能しませんか?HTML _タグ_を使用します。

## 横罫線

```
Three or more...

---

Hyphens

***

Asterisks

___

Underscores
```

3つ以上...

___

ハイフン

___

アスタリスク

___

アンダー スコア

## 改行

改行がどのように機能するかを学ぶための私の基本的な推奨事項は、実験して発見することです -- <Enter>を1回押して(つまり、改行を1つ挿入)、次に2回押して(つまり、改行を2つ挿入して)、何が起こるかを見ることです。あなたはすぐにあなたが望むものを手に入れることを学ぶでしょう。「Markdown Toggle」はあなたの友達です。

ここでは、いくつかのことを試してみてください。

```
Here's a line for us to start with.

This line is separated from the one above by two newlines, so it will be a *separate paragraph*.

This line is also a separate paragraph, but...
This line is only separated by a single newline, so it's a separate line in the *same paragraph*.
```

これが私たちのための行です。

この行は上の行と 2 つの改行で区切られているため、_別の段落_になります。

この行も別の段落で始まっていますが...  
この行は 1 つの改行で区切られているだけなので、_同じ段落_内の別の行です。

(テクニカルノート:_Markdown Here_はGFMの改行を使用するため、MDの2つのスペースの改行を使用する必要はありません。

## YouTube動画

直接追加することはできませんが、次のように動画へのリンクを含む画像を追加できます。

```
<a href="http://www.youtube.com/watch?feature=player_embedded&v=YOUTUBE_VIDEO_ID_HERE
" target="_blank"><img src="http://img.youtube.com/vi/YOUTUBE_VIDEO_ID_HERE/0.jpg" 
alt="IMAGE ALT TEXT HERE" width="240" height="180" border="10" /></a>
```