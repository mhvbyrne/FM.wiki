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

Child documents - can link to external file