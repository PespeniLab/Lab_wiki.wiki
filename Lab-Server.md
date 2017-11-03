The lab server is a linux server hosted... somewhere on campus. It consists of 16 CPUs with 4gb ram/cpu. 64 gb ram total. It is currently running Red Hat Enterprise Linux Server version 7.4 (Maipo). It has 16 TB storage. 

## Accessing the server:

To access the server, you need to use ssh. 
* If you're on campus, this is quite easy. simply `ssh yourUVMusername@pespenilab.uvm.edu`. You'll be asked to provide your uvm password. 
* If you're off campus, you need to use a VPN. More details about this will be posted at some point. 
* also note that you can set up an alias so you don't have to type out the whole ssh address
    - in `~/.ssh/config` add:

```
Host SHORTNAME
	HostName pespenilab.uvm.edu
	User UVMID
```

    - then you can log on using `ssh SHORTNAME`. SHORTNAME can be whatever you want. I used `pesp`.

### X-11 forwarding

To forward graphics back to you machine, X-11 forwarding has to be enabled.  
If you're lucky, you can just:
* `ssh -X pesp`. 
* this will start X-11 and you can simply run R or whatever as you normally would. But you can now see graphics.

If you're unlucky, you'll have to modify a few things. It has been a while since I've done this, but talk to Reid if you want help. If I remember, it is pretty easy. Also update this section if you figure it out. 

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

For testing things, you can just run stuff right in the terminal.

However, for any analysis that is part of a project, you should write a bash script and execute it so you have a record of std error and std out. There are lots of options to do this. Generally we want to:
1. submit a job so it runs in the background.
2. keep the job running even if we log out of the server
3. redirect the stdout and stderr to log files so we have a record of it 

*  adding `&` to the end of any command pushes it to the background. This means you can do other things in your terminal. However, and stdout will still print to screen. ie, `command &`. This command will also end if you exit.
* You can `disown` a job and it should keep running after you log out. 
* you can also redirect the stdout and stderror.
    - `command &>/dev/null &` will prevent any stdout from printing to screen
    - even better, you can tell stderr `>2` and stdout `>1` where to go while running in the background.
        - ie, `command 2> ~/urchin_af/log_out/error 1> ~/urchin_af/log_out/output &`

I recommend one of the following:

1. use `nohup` to keep a job running after you log out and redirect err and out
    * `nohup bash command.sh 2> ~/urchin_af/log_out/error_$(date +"%F_%R").txt 1> ~/urchin_af/log_out/output_$(date +"%F_%R").txt &`
2. use screen or tmux
    * start a session.
    * start your job: `bash command.sh 2> ~/urchin_af/log_out/NAME_stderr_$(date +"%F_%R").txt 1> ~/urchin_af/log_out/NAME_stdout_$(date +"%F_%R").txt &`
    * detach your session
3. in both of the previous, `$(date +"%F_%R")`.txt adds the date and time to the log file output
    - I usually put some sort of descriptor of the job for `NAME` when submitting. You should record the command you used to submit these jobs

Additional `nohup` details:
- you can view running jobs with `jobs`. `jobs -l` gives list of job ids also.
- to kill a job `kill jobnumber`




