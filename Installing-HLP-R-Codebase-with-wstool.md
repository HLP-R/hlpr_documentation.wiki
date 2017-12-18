Assuming `catkin_ws` is an existing workspace and is properly initialized 

    cd into catkin_ws/src/
    $ wget https://raw.githubusercontent.com/HLP-R/hlpr_common/kinetic-devel/rosinstall/kinetic.rosinstall
    $ wstool init ./ kinetic.rosinstall

In the future you can update from all repos using the `wstool update` command.
