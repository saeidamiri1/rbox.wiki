## Short Keys 
------------------

_**ctrl-shift-L**_: to select Gramar.

_**shift+ctrl+K**_: Select Kernel

_**cmd+enter**_: Run code in-line.

_**ctrl-C**_: To interrupt R

_**shift-ctrl-Q**_:  to quit or shutdown R 

_**shift-ctrl-R**_: to restart R

_**shift+alt+R**_: paste scripts in Terminal. 

------------------

### 
Pick the language from grammar in the editor using _**ctrl-shift-L**_ or by clicking the current grammar name in the status bar, presumably you need _R_. 

<img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig1.png" width="200">

Type your codes, the ``Rbox`` has auto-fill; by typing the first letter of function it appears, and by enter on it, the function will appear in the editor.

### Run inline
The code can be run inline, the package Hydrogen provides a modern approach of using Jupyter kernels in Atom. It lets you choose which codes (the whole file, a single line, and a selection) you want to run.  The combination of Hydrogen and Atom provide unique tool to run code inline and in real time to develop the scripts because can keep track of objects and rerun.  

  ![rec1](https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec1.gif)


Editor should recognize the kernel, you should see <img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/Ridle.png"  width="50" height="20">, otherwise from the menu _Packages\rbox\Select kernel_  (_**shift+ctrl+L**_) select R as the kernel of editor. Select a chuck of codes and pressing _**cmd+enter**_ to run the scripts. 

Rbox has menu to run command

<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/menu.png"  width="200" height="200">,


**Note**: One can interrupt R (_**ctrl-c**_),  quit or shutdown kernel R (_**shift-ctrl-q**_), and restart R 
(_**shift-ctrl-r**_).

**Note**, The recalling help of functions or objects in the text editor does not provide a good windows, to have a better presentation, add the  `` display`` function before ``help``, for instance to see the help about ``mean``, type ``display(help(mean))``. The function ``display()`` is very useful to see the output in the editor. 

**Note**: The size of plot might not be desirable, you can easily get the appropriate one using ```options()```, see the following

```
library(repr)
x<-rnorm(10)

options(repr.plot.width=4, repr.plot.height=3)
hist(x)$plot
```

### Run via Terminal
The code can be run in the terminal without leaving Atom. It has access to the terminal, and the code can be transfer to it, click on the plus mark on the left down to open a terminal <img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig2.png" width="100">, the terminal can access R by typing ```R```.  To transfer the codes to terminal, select codes and press  _shift+alt+R_,  the code can be executed line by line as well.  Atom grammar access to several programming languages, by opening new tabs or new windows one can run different codes without interact each other.

Example: Type the following codes, then press shift+alt+R, to see the run 


```
iris<-datasets::iris

newiris<-iris
newiris$Species<-NULL

kc<-kmean(newiris,3)

table(iris$Species,kc$cluster)
```



<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec2.gif">