### abbreviation 
ctrl-shift-L

cmd+enter

shift+alt+R

### 
Pick the language from grammar in the editor using _**ctrl-shift-L**_ or by clicking the current grammar name in the status bar, presumably you need _R_. 

<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig1.png" width="200">

Type you codes, the ``Rbox`` has autofill, so by typing the first letter of function, it appears, by clicking it type in editor, for instance if has for different structures, you can select the right one. 

### Run via text
It facilitate with Jupter via hydrogen, you can select the codes and by clicking _**cmd+enter**_ to run. 

**Remark**, The recalling help of functions or objects in the text editor does not provide a good windows, to have a better presentation, add the  `` display`` function before ``help``, for instance to see the help about ``mean``, type ``display(help(mean))``. The function ``display()`` is very useful to see the output in the editor. 

**Remark**: The size of plot might not be desirable, you can easily get the appropriate one using ``options()```, see the following

```
library(repr)
x<-rnorm(10)

options(repr.plot.width=4, repr.plot.height=3)
hist(x)$plot
```
  ![rec1](https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec1.gif)

### Run via Terminal
ATOM has access to the terminal, and the code can be transfer to it, click on the plus mark on the left down and open a terminal 
<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig2.png" width="150">

<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig3.png" width="150">

You can open several terminals and use simultaneously. Presumably your R is accessible via editor, type ``R`` to run R, then type your codes in the Atom editor and press _shift+alt+R_ to run codes line by line, or select lines and press 
shift+alt+R.  For instance type the following codes, select them and press _shift+alt+R_  to see advanced plot via plotly.  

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



<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec2b.gif">