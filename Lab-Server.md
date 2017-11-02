The lab server is a linux server hosted... somewhere on campus. It consists of 16 CPUs with 4gb ram/cpu. 64 gb ram total. It is currently running Red Hat Enterprise Linux Server version 7.4 (Maipo). It has 16 TB storage. 

## Accessing the server:

To access the server, you need to use ssh. 
* If you're on campus, this is quite easy. simply `ssh yourUVMusername@pespenilab.uvm.edu`. You'll be asked to provide your uvm password. 
* If you're off campus, you need to use a VPN. More details about this will be posted at some point. 

## File Structure

### your home directory 

* Each user has their own home directory. Access this using `~/`. This is where you go when you log on. 
    - This home directory should host all of your projects. A directory for each. 
    - Generally, I'd recommend structuring your projects in some consistent way. I do something like the following:  

  |-Project_name  
  |  |-scripts  
  |  |-figures  
  |  |-data  
  |  |-analysis  
  |  |-variants  
  |  |-log_out  

you can do this however you want. The important thing to have is:
* scripts directory that contains all of you commands. And that you push to github
* log directory to save your stderr and std out of each job. See further down for how to redirect these. 

### lab directory

* there is also a general directory at `/data/`
    - Yes, it is confusing why this is called data when there are many other things besides data in it. c'est la vie
        - actually, Melissa, is this where you want all raw data stored?
            - if so, perhaps we should consider moving scripts, programs, etc to a new directory?
            - thinking a `scripts`, `bin`, `data`, directory each?
    - within this, there are a number of directories. The most important is `/data/programs/`, which is where various installed programs are located. 

## submitting jobs






