We split our computing between the Pespeni Lab Server and the [Vermont Advanced Computing Core](http://www.uvm.edu/vacc/user-guide) (VACC or "Blue Moon"). The name of the lab server is currently under heated debate. A forthcoming vote will determine the name. If you need access to either of these, talk to Melissa. 

Currently, we only have 10,000 compute hours on Blue Moon. This isn't a lot, but it is the right price (aka: free). Therefore, only use Blue Moon for big jobs that take advantage its resources. For example, if you have high memory requirement (i.e, assembling a transcriptome), or need to parallelize your job- aligning or variant calling. 10,000 little jobs run a lot faster than 1 big job. Always split if possible, even on the lab server. 

Everything written here assumes you have a basic understanding of the command line. It is also written from a mostly unix/mac perspective, because I don't know how PCs work. 

1. If you don't know what the command line is, a seemingly decent bash tutorial is [here](https://ryanstutorials.net/linuxtutorial/). or maybe [this one](http://www.fredhutch.io/articles/2017/01/05/command-line-cozy/). I haven't really looked closely at these and there are certainly many others that are probably better. If you find good ones, please update this section.
2. Hopefully someone at some point will update this to make it work on a PC. Windows recently came out with bash, which you should use and will make everything easier. 

## Accessing the server:

To access the server, you need to use ssh. 
* If you're on campus, this is quite easy. simply `ssh yourUVMusername@pespenilab.uvm.edu`. You'll be asked to provide your uvm password. 
* If you're off campus, you need to use a VPN. More details about this will be posted at some point. 

General information:

* OS: 
    - NAME="Red Hat Enterprise Linux Server"
    - VERSION="7.4 (Maipo)" 
* Hardware:
    - CPU(s): 16
    - ram/cpu: 4
    - total ram: 64

* General file structure

