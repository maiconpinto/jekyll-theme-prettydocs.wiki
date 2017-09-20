# Welcome to the Jekyll Theme PrettyDocs wiki!

## Emmet tips

Here some tips for who use Emmet plugin.

### promo-block 

```html
div#promo-block.promo-block>div.container>div.promo-block-inner>((h3.promo-title.text-center>i.fa.fa-heart>a)+(div.row>((div.figure-holder.col-md-5.col-sm-6.col-xs-12>div.figure-holder-inner>((a>img.img-responsive)+(a.mask>i.icon.fa.fa-heart.pink)))+(div.content-holder.col-md-7.col-sm-6.col-xs-12>div.content-holder-inner>((div.desc>((h4.content-title>strong)+p+(p>strong.highlight)))+(div.author>a))))))
```

### doc-block

```html
div.doc-wrapper>div.container>((div#doc-header.doc-header.text-center>(h1.doc-title>i.icon.fa.fa-paper-plane{Quick Start})+(div.meta>i.fa.fa-clock-o{Last Update on}))+(div.doc-body>((div.doc-content>div.content-inner>section.doc-section#download-section>(h2.section-title{Download})+(div.section-block))+(div.doc-sidebar.hidden-xs>nav#doc-menu>li>a.scrollto[href=#download-section]{Download}))))
```

### content - section

```html
section#name-section.doc-section>((h2.section-title)+(div.section-block))
```

### content - nav (li item)

```html
li>a.scrollto[href=#name-section]
```

### content - faq page

```html
section.doc-section#name-section>((h2.section-title{General})+(div.section-block>((h3.question>i.fa.fa-question-circle+{ Question})+(div.answer{Answer}))))
```

### content - faq page - sections itens

```html
div.section-block>((h3.question>i.fa.fa-question-circle+{ Question})+(div.answer{Answer}))
```
