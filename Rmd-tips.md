In Rmd when you render a document, it does this as a new session - so none of the temporary objects will be present. You will need to load them in.

Cheat sheets - https://www.rstudio.com/resources/cheatsheets/

Install package xaringan, and then run code ```xaringan::inf_mr()``` can be used to view knitted document simultaneously in Rmd - might not work for bookdown though.

Can use output: in YAML to determine output, can have multiple outputs and these will be shown in knitting tab.

Can change fig_height and fig_width using knitr - https://yihui.name/knitr/options/

Consult Pandoc documentation to see what is passed through pandoc - https://pandoc.org/MANUAL.html - and to see all the things that are possible in PanDoc Markdown.

Use bibtex for references - they are handled by LaTeX.

Leave a line between adjacent but different entries. To avoid confusing the Markdown renderer.

## R code chunks
````
```{r}

```
````

Figures from R code will be placed immediately after code. 

Can use fig.cap in the chunk options, and if the document output format supports the option fig_caption: true (I presume this is in YAML).

Child documents - can link to external file

Can use kableExtra to design better tables https://cran.r-project.org/package=kableExtra 

It is difficult to make a complex table work for both PDF and HTML output. 