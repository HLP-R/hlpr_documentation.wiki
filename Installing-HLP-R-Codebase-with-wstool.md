# Setting up the codebase quickly and concisely

## Grabbing HLP-R specific packages with `wstool`
Wstool allows quick pulling of non-rosdep packages from hosted repositories. In the following steps we'll setup a kinetic rosinstall file that will make installing and keeping all hlp-r repositories up to date simple.

### Installing all hlp-r repos
Assuming `catkin_ws` is an existing workspace and is properly initialized 


    $ cd ~/catkin_ws/src/
    $ wget https://raw.githubusercontent.com/HLP-R/hlpr_common/kinetic-devel/rosinstall/kinetic.rosinstall
    $ wstool init ./ kinetic.rosinstall

Installing the required dependencies


    $ sudo apt-get install ros-kinetic-joy ros-kinetic-moveit ros-kinetic-map-server ros-kinetic-move-base-msgs -y

### Pulling updates from hlp-r repositories
Assuming `catkin_ws` is an existing workspace and is properly initialized 
    
    $ cd ~/catkin_ws/src/
    $ wget https://raw.githubusercontent.com/HLP-R/hlpr_common/kinetic-devel/rosinstall/kinetic.rosinstall
    $ wstool init ./ kinetic.rosinstall

In the future you can update from all repos using the `wstool update` command.

     $ wstool update

## Grabbing dependencies from package.xml
`rosdep` is another helpful tool in quickly sorting out necessary packages. It will pull packages listed in `package.xml` manifest files from the main `rosdep` listing, reducing the number of packages needed to install by hand.


To grab dependencies from packages in your workspace...

    cd into root of catkin workspace
    rosdep update
    rosdep install --from-paths src --ignore-src --rosdistro=$ROS_DISTRO -y
    