First, I noticed that we can only ls the current directory.
Then I explored what we have in the current directory with cat - getting the first flag and code of the control.py.
Then, in control.py, I noticed the command injection vulnerability for the cmd_cat function. 
Then I couldn't figure out how to run `/usr/bin/grade`, but I understood that we can see what is inside that script with `cat /usr/bin/grade`. I have realized that it is just a wrapper of `sudo -u grader /home/grader/grade.py`. 
So I called `cat flag.txt | sudo -u grader /home/grader/grade.py` to get the second flag.
