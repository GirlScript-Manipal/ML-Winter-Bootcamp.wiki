Welcome to the ML-Winter-Bootcamp wiki!
# Task 1: Learning Python


* This week will be dedicated to learning Python basics.
  [Link for the course](https://www.youtube.com/watch?v=rfscVS0vtbw)

* As per instructions given on youtube, you may wish to install PyCharm [from here](https://www.jetbrains.com/pycharm/download/#section=windows) or you can 
  do it in on your preferred editor like VScode, however, make sure to install the python interpreter.

* Please complete at least 75 % of the course video from the youtube link given and solve the given problem statements.

### Task Instructions: 
* 1. Remove all empty tuples from a list. Perform this task using both reverse() function and filter() function.
  2. Find the Transpose of a matrix using [Nested List Comprehensions](https://www.geeksforgeeks.org/nested-list-comprehensions-in-python/) and Numpy.
  NOTE: Use the following instructions for Numpy. [Installation Procedure](https://phoenixnap.com/kb/install-numpy), [Using Numpy examples](https://www.geeksforgeeks.org/numpy-in-python-set-1-introduction/) 
  
**Additional resources for numpy can be found in [Week 1 Additional Resources](https://github.com/GirlScript-Manipal/ML-Winter-Bootcamp/wiki/Week-1---Additional-Reading-and-Resources)**
___________________________________________________________________________
**Do refer the additional resources for week 1 as well in order to get ready and set the foundation for learning all the ML Algorithms starting from Week 2**

* Once you have gotten the successful code, create a directory specifically for this task and make folders for each week call it Week 1, Week 2 etc. and add your .py files there.

# Task 2: Understanding Git

* Open Git Bash in your project folder and run the following commands to make a folder for each week<br/>
Example:
```
mkdir week1
cd week1
```
* Set up this repo on your computer and understand Git basics

* Open Terminal and clone the repository using  `git clone https://github.com/GirlScript-Manipal/Girlscript-Dev-Bootcamp.git`
* Move to this directory using `cd Girlscript-Dev-Bootcamp`

* Create a new branch with your name using the command `git checkout -b <branch-name>`, with branch name in format <first-name>"-"<last-name>. eg.- `git checkout -b <your-name-here>`

* All commits should be made to your own branch, **Never commit to main, never ever**. To prevent this always check what branch you're on before committing any changes. To check current branch: `git branch`, To change to a branch: `git checkout <branch-name>`

* To pull solutions after they are uploaded to main, change branch to main and do a git pull.<br/>
`git checkout main`
`git pull origin main`

* Make Sure to switch back to your own branch after viewing the solutions

# Task 3: Push your code

* After your task is done you need to push it to GitHub
* Make sure you are in the root of your project and not in your week folder before running these commands. You can come out of your week folder with the command `cd ..`
* Add files to be committed using the command `git add .` (the "." after add means all files in the current directory will be added)
* Add a descriptive commit message for the same. Command- `git commit -m "<message>"`. Mention any errors or issues in the code in the commit message, if any.
* Finally, push your code. command - `git push origin <branch-name>`

```
git checkout -b <branch-name> // Use your full name in the format first-last for your branch name
git checkout <branch-name>	// to make sure you are in your own branch
git add .	// adds all files and subfolders to be committed in the current directory
git commit -m "message"
git push origin <branch-name>
```