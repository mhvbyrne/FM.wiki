In Rmd when you render a document, it does this as a new session - so none of the temporary objects will be present. You will need to load them in.

Cheat sheets - https://www.rstudio.com/resources/cheatsheets/

Install package xaringan, and then run code ```xaringan::inf_mr()``` can be used to view knitted document simultaneously in Rmd - might not work for bookdown though.

Can use output: in YAML to determine output, can have multiple outputs and these will be shown in knitting tab.

Can change fig_height and fig_width using knitr - https://yihui.name/knitr/options/

Consult Pandoc documentation to see what is passed through pandoc - https://pandoc.org/MANUAL.html - and to see all the things that are possible in PanDoc Markdown.

Use bibtex for references - they are handled by LaTeX.

Leave a line between adjacent but different entries. To avoid confusing the Markdown renderer.

# R code chunks
````
```{r}

```
````

Figures from R code will be placed immediately after code. 

Can use fig.cap in the chunk options, and if the document output format supports the option fig_caption: true (I presume this is in YAML).

Child documents - can link to external file

Can use kableExtra to design better tables https://cran.r-project.org/package=kableExtra 

It is difficult to make a complex table work for both PDF and HTML output. 

# Other coding languages and Rmd
You can use different coding languages such as Python, C++, SQL, ruby with Knitr.

## R package htmlwidgets
Can use HTML widgets to add interactive elements to online Rmd document.

Can use R package webshot which will take a screen shot of the htmlwidget when converting to pdf and and the PhantomJS package (via webshot::install_phantomjs()).

## Shiny
Can use shiny for user entered data to interact with R code you have written. Not normally possible to use active R code online - https://shiny.rstudio.com.

# Documents
You should use H1 headers in the document - otherwise your H2 headers will be numbered with 0.1, 0.2

Use tabbed sections if you don't want subheadings to appear on separate standalone sections online.

```
## Quarterly Results {.tabset}

### By Product

(tab content)

### By Region

(tab content) 
```

![](https://bookdown.org/yihui/rmarkdown/images/tabset.png)

For images you can also use fig_retina - which specifies the scaling for retina displays.

Can print datafrmaes using `df_print`. There are some different settings the you can use - can use pagination to prevent huge tables from forming, but to split them into tables that have separate pages in a table format.

![](https://bookdown.org/yihui/rmarkdown/images/paged.png)


