Pick the language from grammar in the editor using ctrl-shift-L or by clicking the current grammar name in the status bar, presumably you need _R_. 

<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig1.png" width="200">

Type you codes, the ``Rbox`` has autofill, so by typing the first letter of function, it appears, by clicking it type in editor, for instance if has for different structures, you can select the right one. 

### Run via text
It facilitate with Jupter via hydrogen, you can select the codes and by clicking cmd+enter to run. To see the help about function, add the  `` display`` function before ``help`` to have very good view or result, it is define in the autofill, for instance to see help about mean, ``display(help(mean))``. The function  ``display()`` is vey usefull to see the output in the editor. 
  

### Run via Terminal


Example: Type the following codes, then press shift+alt+R, to see the run 
```
library("plotly")
set.seed(100)
x <- rnorm(1000)
y <- rchisq(1000, df = 1, ncp = 0)
group <- sample(LETTERS[1:5], size = 1000, replace = T)
size <- sample(1:5, size = 1000, replace = T)

ds <- data.frame(x, y, group, size)
p <- plot_ly(ds, x = x, y = y, mode = "markers", split = group, size = size) %>%layout(title = "Scatter Plot")

htmlFile <- tempfile(fileext = '.html')
htmlwidgets::saveWidget(p, "fig1.html")
fig1a<-paste(getwd(),"/fig1.html",sep="")
utils::browseURL(fig1a)
```
