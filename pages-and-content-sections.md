It would be shocking if you ONLY wanted a landing page. You may want to list your publications, make a blog, list useful resources, etc. To do this you may consider creating a content section with some pages. 

# Content Section

A content section is a named collection of pages. The template has 3 content sections:

- blog
- publications
- another_section

All content sections live in the "content" directory and will appear on your website as:

```https://<base url>/<section name>```

so for the template 


- blog -> ```https://personal.mathgradboard.com/blog```
- publications -> `https://personal.mathgradboard.com/publications/`
- another_section -> `https://personal.mathgradboard.com/another_section/`

## Creation 

If you want to create a content section all you need to do is create a directory under `content` with name `<section name>`. After creating `<section name>` you need to create inside `<section name>` a text file with the name `_index.md`. This file tells hugo that this folder contains a collection of pages. 

Note that by default new content sections aren't included in the menu bar. They must be configured in the `config.yaml > navbar` section. Info found in the related [Navbar](Navbar-Section) article. 


## removing

To remove a content section you can delete the `<section name>` directory. 

# Page

A page is a discrete page on the site. Each content section in the template has a number of pages, a useful pages to reference is 
[https://personal.mathgradboard.com/publications/talk1/](https://personal.mathgradboard.com/publications/talk1/). When created a page will be listed on its parent section's landing page `https://<base url>/<section name>`. 


## Creation 

To create a page in `<section name>` you need to create a directory with the name `<page name>` under `<section name>`. Inside the new `<page name>` directory you should create a file named `index.md`. Including this document tells hugo that this is a content directory. The new `index.md` is a markdown document that will contain all of the content of the new page. In the template reference `content/publications/talk1/index.md` for an example. For a guide on writing markdown reference [https://www.markdownguide.org](https://www.markdownguide.org). If you would like to include images or other content onto this page you can include it in the `<page name>` directory. 


## removing

To remove a page you can delete the `<page name>` directory. 

