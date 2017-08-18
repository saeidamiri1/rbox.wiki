### abbreviation 
_**ctrl-shift-L**_: to select Gramar.

_**cmd+enter**_: Run code in-line.

_**shift+alt+R**_: paste scripts in Terminal. 

_**shift+ctrl+K**_: Select Kernel

### 
Pick the language from grammar in the editor using _**ctrl-shift-L**_ or by clicking the current grammar name in the status bar, presumably you need _R_. 

<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig1.png" width="200">

Type your codes, the ``Rbox`` has auto-fill; by typing the first letter of function it appears, and by enter on it, the function will appear in the editor.

### Run inline
The code can be run inline, the package Hydrogen provides a modern approach of using Jupyter kernels in Atom. It lets you choose which codes (the whole file, a single line, and a selection) you want to run.  The combination of Hydrogen and Atom provide unique tool to run code inline and in real time to develop the scripts because can keep track of objects and rerun.  Editor should recognize the kernel, you should see, otherwise from the menu _Packages\rbox\Select kernel_  (_**shift+ctrl+L**_) select R as the kernel of editor. Select a chuck of codes and pressing _**cmd+enter**_ to run the scripts. 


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
iris<-datasets::iris

newiris<-iris
newiris$Species<-NULL

kc<-kmean(newiris,3)

table(iris$Species,kc$cluster)
```



<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec2b.gif">