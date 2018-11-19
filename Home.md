# Home Tips

The first step is to add title attribute on your header of Page Home.

```
# index.md

---
title: Documentation
---
```

The next step we can change the branding title. There are two ways how to do this.

On your `_config.yml` you have two attribute: `branding` or `branding_title`.

# brading 

The attribute `branding` will be use when you want to customize code fully of your branding section.

For example:

```
branding: >-
    <h1 class="logo">
        <span aria-hidden="true" class="icon_documents_alt icon"></span>
        <span class="text-highlight">Pretty</span><span class="text-bold">Docs</span>
    </h1>
```

# brading_title

The attribute `branding_title` will be use when you want to customize only title of branding section.

For example:

```
branding_title: >-
    <span aria-hidden="true" class="icon_documents_alt icon"></span>
    <span class="text-highlight">Pretty</span><span class="text-bold">Docs</span>
```

OR, only a simple title:

```
branding_title: My Personal Project
```

Below, you find all attributes that you can to change to customize your page Home. 

# Attributes on \_config.yml 

## home

#### branding
#### branding_title
#### tagline
#### tagline_subtitle
#### socials
#### github_repository
#### github_username *already exists*
#### twitter_share
#### twitter_username *already exists*

## cards-section

#### cards_title
#### description *already exists*
#### download_url
#### card_start
#### card_start_title
#### card_start_intro
#### card_start_link
#### card_components
#### card_components_title
#### card_components_intro
#### card_components_link
#### card_charts
#### card_charts_title
#### card_charts_intro
#### card_charts_link
#### card_faqs
#### card_faqs_title
#### card_faqs_intro
#### card_faqs_link
#### card_showcase
#### card_showcase_title
#### card_showcase_intro
#### card_showcase_link
#### card_license
#### card_license_title
#### card_license_intro
#### card_license_link

# I want full control about code generated

However, if you want more control about code, and to you do not need change so many attributes on \_config.yml, you will need to create `\_includes/home.html` file and put your code there. This way you have full control about code generated, but in this case, you need more HTML skills.