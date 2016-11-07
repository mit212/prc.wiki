Here is a basic introduction to git. The goal is to give you the most relevant information about git for the students of 2.12.

# What is GIT
GIT is a version control software. It allows you to code effectively as a team:
* You can know what's changed and who changed it.
* Revert to previous code.
* Backup at a remote site, e.g. ```github.com```.
* Resolve conflicts between your changes and other's changes.

# Why version control and GIT?
Version control is a must for professional engineering. Huge companies like google do it, MIT labs do it, and even high school students do it. There are some other version control software but we choose git because it is the most common and popular one in the world in recent years (I mean around 2016). All the major ROS packages are also on git. We hope you can learn and use it while you develop your project. It takes some time to familiarize the flow but after that I believe you'll benefit from this tool for now and your future career. So be patient.

# How to use GIT?
We'll first go through a basic scenario where you want to copy the template prc repo, make some changes and push to your team's remote site on github.com. Then we'll talk about some common issues when using git.

## Pre-requisite
* An account on ```github.com```.
* A repo created on ```github.com``` that you have access to. There is a url associated with the repo. TA can give you access to your team repo under ```mit212``` organization. Or you can create your own for practice. We'll use ```https://github.com/mit212/team1a.git``` as an example.

## Setup and do first commit and push
### Setup your repo
First we clone the template prc repo down to your PC as you did in the labs. And change the remote url to your team's repo on github.
```
git clone https://github.com/mit212/prc.git
cd prc
git remote set-url origin https://github.com/mit212/team1a.git  
```
This repo includes the history of all the changes, so you can work without connected to Internet.

Make a copy of the prc folder with your team id (e.g. team1a)
```
cp -r prc team1a
```

### Commit and push
Then we can change/add/delete some files. For example, We do the following changes.

1. In ```catkin_ws/src/me212bot/scripts```, we add ```obstacle_avoidance.py```.
2. In ```catkin_ws/src/me212bot/scripts/apriltag_navi.py```, we change some parameters.
3. We delete ```catkin_ws/src/me212bot/scripts/viz.launch```.

Now we can commit the changes to the local repo on your machine. We will use GIT GUI to help us. You need to go into any place in the directory to invoke the gui.
```
cd ~/team1a
git gui  # show git gui
```
In git gui, you will do the following steps to commit a change. The corresponding commands are listed in the parentheses.

1. Review the changes. (```git status```)
![1-review](image/1-review.png)
2. Add the files that you want to commit. (```git add filename```)
![2-add](image/2-add.png)
3. Commit the changes with a message. (```git commit -m 'change parameter'```)
![3-add](image/3-commit.png)
4. If this is the first time you commit the change, commit will fail, and you need to set the *User Name* and *Email Address* that you registered on github.com in ```Menu/Edit/Options```. This is to distinguish who did the changes in that commit. (```git config user.name "Peter Yu"; git config user.email "peterkty@..."```)
![3-commit-author-info](image/3-commit-author-info.png)
5. Push the local commits to the remote site. You'll need to enter username/password for the github. (```git push```)
![4-push](image/4-push.png)

Now you should see commits get pushed to ```https://github.com/mit212/team1a.git```.

From now on, you'll follow the flow of commit and push for the most of the time. Now we will have several how-to's of using git.

## How to update the local repo from the remote
```
cd ~/team1a
git pull  # this needs to be done inside the local repo
```
It is a good practice that you always do git pull before starting to work on your local repo. Also, do commit and push your changes on a regular basis. These will avoid conflicts.

## How to resolve conflicts
Sometimes, two members in the team make changes to the same file. For example A changed a.py first and pushed it before B want to push. Then the push will not be successful. The first thing to do is make sure B commits the changes locally and then pull A's changes.

Sometimes git can help merging the changes, if the changes are in different files or different places in the same file. Then follow this [tutorial](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) to resolve it and push it.

## How to revoke changes I made to a file since last commit.
In git gui, select the file you want to revoke, and then Ctrl-J.

## After setup the repo how to clone my repo on another computer.
```git clone https://github.com/mit212/team1a.git```

## More questions?
Since git is so widely used, it is very easy to find answers of how to do X in git by literally typing the questions in Google. So hopefully now you can use git in the simplest work flow. Based on this, you can practice it and learn more techniques of git from online resources. Here are some important concepts to learn by yourself:
* [Pull request](https://www.atlassian.com/git/tutorials/making-a-pull-request/how-it-works)
* [Git branch](https://www.atlassian.com/git/tutorials/using-branches)

## Get extra credit for lab score ($$?)
Complete the above instruction and send Peter (peterkty) a link to your repo.