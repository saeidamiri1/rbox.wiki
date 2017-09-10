## Shortcut  Keys 
------------------

_**Shift+Ctrl+L**_: Select Gramar

_**Shift+Ctrl+K**_: Select Kernel

_**Shift+Ctrl+W**_: Open Watch

_**Shift+Ctrl+E**_: Remove Watch

_**Shift+Ctrl+O**_: Show the result in new window

_**Ctrl+Enter**_: Run code in-line

_**Ctrl+C**_: Interrupt R

_**Shift+Ctrl+Q**_: Quit or shutdown R 

_**shift+Ctrl+R**_: Restart R

_**Alt+R**_: Paste scripts in Terminal

------------------

### 
First choose the language from the grammar in the editor using the  _**Shift+Ctrl+L**_ or by clicking the current grammar name in the status bar <img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig1.png" width="200">, presumably you need _R_. 

Type your codes, the Atom has auto-fill; by typing the first letter of function it appears that can be selected entering it. 

### Run inline
The code can be run inline, the package Hydrogen provides a modern approach of using Jupyter kernels in Atom. It lets you choose which codes (the whole file, a single line, and a selection) you want to run. The combination of Hydrogen and Atom provide unique tool to run code inline and in real time to develop the scripts because can keep track of objects and rerun.  

  ![rec1](https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec1.gif)

The Atom should recognize the kernel, you should see <img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/Ridle.png"  width="50" height="20"> which means Atom has access the R's kernel, otherwise you manually should choose the R's kernel from the menu _Packages>Rbox>Select kernel_  (_**Shift+Ctrl+L**_) as the kernel of editor. Then select a chuck of codes and pressing _**Ctrl+Enter**_ to run the scripts. If you want to have the outputs in a separate window, press _**Shift+Ctrl+O**_. Hydrogen can create small windows, called watch,  to type and run the codes with messing the main codes, _**Shift+Ctrl+W**_.  

Rbox has menu to run the commands

<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/menuwin.png"  width="200" height="200">,

**Note**: one can interrupt R (_**Ctrl+C**_),  quit or shutdown kernel R (_**Shift+Ctrl+Q**_), and restart R 
(_**Shift+Ctrl+R**_).

**Note**: the recalling help in the text editor does not provide a good windows, to have a better presentation, add the  `` display`` function before ``help``, for instance to see the help about ``mean``, type ``display(help(mean))``. The function ``display()`` is very useful to see the output in the editor. 

**Note**: The size of plot might not be desirable, Watch's window (_**Shift+Ctrl+W**_) provides better place to run plot, otherwise you can easily get a good figure using changing the ```options()```, see the followings

```
library(repr)
x<-rnorm(10)

options(repr.plot.width=4, repr.plot.height=3)
hist(x)$plot
```

### Run via Terminal
The code can be run in the terminal without leaving Atom. It accesses to the terminal, and the code can be transfer to it, click on the plus mark on the left down <img src="https://github.com/saeidamiri1/rbox/blob/forwiki/fig2.png" width="100"> to open a terminal, typing ```R``` (```R.exe```) to run R in the terminal. To transfer the codes to terminal, select codes and press  _Shift+Alt+R_,  the scripts can be executed line by line as well. Atom grammar accesses to several programming languages, by opening new tabs or new windows one can run different codes without interact each other.

Example: Type the following codes, then press _Shift+Alt+R_ to see the run them.  


```
iris<-datasets::iris

newiris<-iris
newiris$Species<-NULL

kc<-kmean(newiris,3)

table(iris$Species,kc$cluster)
```



<img src="https://raw.githubusercontent.com/saeidamiri1/generalfiles/master/rec2win.gif">