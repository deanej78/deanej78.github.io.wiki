[[_TOC_]]

#Wiki List
<<AllPages()>>
<<GlobalTOC()>>

#Todo

- [] Todo

#Markdown syntax

##FootNote

[^footnode]
This is example[^footnote]

##Tag

tags:
  - markdown
  - Language

##Catagories

catagories:
  - tech

##Table

|sub1 | sub2 | sub3|
|-----|-----:|:-----:|
| a | \$1000| 5 |
| b | \$1200| 3 |
| c | \$1030| 7 |
| d | \$1600| 8 |

##Digam

```flow
st=>start: Start
e=>end
op=>operation: My Operation
cond=>condition: Yes or No?

st->op->cond
cond(yes)->e
cond(no)->op
```

```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob-->Alice: I am good thanks!
```

[^footnotes]:
    > This is Foot Notes
