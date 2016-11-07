On a robot computer or lab desktop, you can follow these steps after you create a new repo from the GIT tutorial. If you are using your own machine, follow the *Install Software* instructions at the end of this tutorial before you proceed.

1. Locate where is your repo. It is recommended to put it directly under your home folder. I.e. your repo is at ```/home/robot/team1a/```.

2. Then you can type ```setenv team1a```.

3. And do ```rebash```.

4. Later you can use ```getenv``` to know the current environment.

# Under the hood
Here we explain what is going on when you type the above commands.

Shell script ```~/.bashrc``` will be invoked to setup the shell environment variables when the shell starts.
If you set environment to [ENV], the ```~/.bashrc``` will run ```~/[ENV]/software/config/environment.sh```.

## Bashrc file
Now let's take a look what's in side ```~/.bashrc```. Use a text editor like geany to open the file by ```geany ~/.bashrc```. There is a section looks like the following. Usually it will fall into the default * category of the CASE.
```
case $ENV in
    "lab5")
       if [ -f $HOME/me212lab5/software/config/environment.sh ]; then
         source $HOME/me212lab5/software/config/environment.sh
       fi
       ;;
    "prc") 
       if [ -f $HOME/prc/software/config/environment.sh ]; then
         source $HOME/prc/software/config/environment.sh
       fi
       ;;
     *)   # By default will find the $ENV under $HOME directory
       if [ -f $HOME/$ENV/software/config/environment.sh ]; then
         source $HOME/$ENV/software/config/environment.sh
       fi
       ;;
esac
```

## Project environment file
Open the file $HOME/$ENV/software/config/environment.sh. This file has a section to include ROS environment and also other aliases and functions. The section that setup ROS looks like the following:
```
set_ros()
{
  if [ -f $CODE_BASE/catkin_ws/devel/setup.bash ]; then
    source $CODE_BASE/catkin_ws/devel/setup.bash
  else
    source /opt/ros/kinetic/setup.bash
  fi
}
```
# Install software on your Ubuntu 16.04.01 machine
If you want to work on your laptop, do the following things to install related software.
```
git clone https://github.com/mit212/me212bashrc.git
cd me212bashrc
./install.sh           # need sudo password
./install_software.sh  # will take some time
source ~/.bashrc       # reload the new ~/.bashrc file
```

