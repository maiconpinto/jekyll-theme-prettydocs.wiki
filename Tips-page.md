# Emmet tips

Here some tips for who use Emmet plugin.

After your to include header.html, you would to start with the content of pages. For example:

```
{% include header.html
    icon="fa fa-hashtag"
    title="Quick Start"
    bold="Page"
%}

div.doc-wrapper>div.container>((div#doc-header.doc-header.text-center>(h1.doc-title>i.icon.fa.fa-paper-plane{Quick Start})+(div.meta>i.fa.fa-clock-o{Last Update on}))+(div.doc-body>((div.doc-content>div.content-inner{<!-- #sections of page-->})+(div.doc-sidebar.hidden-xs>nav#doc-nav>ul#doc-menu.nav.doc-menu[data-spy="affix"]>{<!-- nav li item-->}))))
```

Below, tips that make life easier for those who use the Emmet plugin in their Editor.

## Content

Below, tips to create content of the pages.

### Wrapper (.doc-wrapper)

Everything start here. Every page to have the same structure. Becasue it, each page that you will create, should start so.

```html
div.doc-wrapper>div.container>((div#doc-header.doc-header.text-center>(h1.doc-title>i.icon.fa.fa-paper-plane{Quick Start})+(div.meta>i.fa.fa-clock-o{Last Update on}))+(div.doc-body>((div.doc-content>div.content-inner{<!-- #sections of page-->})+(div.doc-sidebar.hidden-xs>nav#doc-nav>ul#doc-menu.nav.doc-menu[data-spy="affix"]>{<!-- nav li item-->}))))
```

### Sections Pages (.doc-section)

Each page have your own structure html. Thinking this, follow below some tips to favor each section of the pages.

**Quick Start Page:**

```html
section#download-section.doc-section>((h2.section-title{Download})+(div.section-block>p{<!-- content -->}))
```

**Components Page**

```html
section#dashboards.doc-section>((h2.section-title{Dashboards})+(div.section-block>{<!-- content -->}))
```

**Charts Page**

```html
section#chartjs.doc-section>((h2.section-title{Chart.js})+(div.section-block>{<!-- content -->}))
```

**FAQS Page**

```html
section#general.doc-section>((h2.section-title{General})+(div.section-block>((h3.question>i.fa.fa-question-circle+{ Your question})+(div.answer{Your Answer}))))
```

**Showcase Page**

```html
section#free-themes.doc-section>((h2.section-title{Free Themes})+(div.section-block>{<!-- content -->}))
```

**License & Credits Page**

```html
section#license.doc-section>((h2.section-title{PrettyDocs License})+(div.section-block>{<!-- content -->}))
```

## FAQS Page

Below, some tips to favor the FAQs page.

```html
div.section-block>((h3.question>i.fa.fa-question-circle+{ Question})+(div.answer{Answer}))
```

## Elements

Below, tips of parts (elements) of codes used to make it easier to use the theme.

### Menu items (.doc-menu li)

Below, tip to create items of menu.

```html
li>a.scrollto[href=#name-section]{Name Section}
```

### Submenu items (li .doc-sub-menu)

```html
li>((a.scrollto[href=#name-section]{Name Section})+(ul.nav.doc-sub-menu{<!-- doc-menu li item -->}))
```

### Promocional block (.promo-block)

```html
div#promo-block.promo-block>div.container>div.promo-block-inner>((h3.promo-title.text-center>i.fa.fa-heart>a)+(div.row>((div.figure-holder.col-md-5.col-sm-6.col-xs-12>div.figure-holder-inner>((a>img.img-responsive)+(a.mask>i.icon.fa.fa-heart.pink)))+(div.content-holder.col-md-7.col-sm-6.col-xs-12>div.content-holder-inner>((div.desc>((h4.content-title>strong)+p+(p>strong.highlight)))+(div.author>a))))))
```