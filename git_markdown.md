# Ordinary Markdown

## - Header Tags

# H1 Tag
## H2 Tag
###### H6 Tag

# Horizontal rules

Three or more...

---
Hyphens
***
Asteriks
___
Underscores

## - Text Formating

##### - Bold
**bold** also __bold__  

##### - Italic
*italic* also _italic_  

###### - Hyperlink
[Hyperlink](https://www.google.com.br)  
https://www.google.com - automatic!

##### - Blockquotes
I said:  
> Let it be!  
> Cause that's me.

##### - Inline code
I think you should use an  
'<addr>' element here instead.  
'this = works'?

##### - Lists:

* Unordered
* Two
* Three
    * Three .1
    * Three .2

- Unordered
- Two
- Three
    - Three .1
    - Three .2

1. Ordered
2. Two
3. Three
    4. Three .1
    5. Three .2

##### - Images:

![Github Logo](/images/logo.png)  
Format: ![Alt Text](url)

# Github Markdown

Ignore markdown by placing a \ before the markdown symbol: \*\*Not Bold\*\*.  

## - Syntax:
'''python
def test(param)
    # Identation need to be four spaces
    print("Hell on earth!")
    var status = 666
'''

Task list:
- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item

If you include a task list in the first comment of an Issue, you will get a handy progress indicator in your issue list. It also works in Pull Requests!

Tables:
First row is separated with - and the columns with |
First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column

SHA ref:
You can link to a commit using it's SHA-1 Hash
16c999e8c71134401a78d4d46435517b2271d6ac
mojombo@16c999e8c71134401a78d4d46435517b2271d6ac
mojombo/github-flavored-markdown@16c999e8c71134401a78d4d46435517b2271d6ac

Issues ref:
To link a Issue within the same repo
#1
mojombo#1
mojombo/github-flavored-markdown#1

User ref:
@lupins to notify that person to come and look at this

Strikethrough:
Any words within two ~ will be ~~crossed out~~.

Emoji:
Yes! :feelsgood: :octocat:
Complete list: https://www.webpagefx.com/tools/emoji-cheat-sheet/

Sources:

https://guides.github.com/features/mastering-markdown/

