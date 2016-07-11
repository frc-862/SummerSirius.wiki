### Prerequisites
These steps should be followed after you have followed the "Installing Eclipse" part of the WPILib setup guide found [here](https://wpilib.screenstepslive.com/s/4485/m/13809/c/88899) (NOTE: Even if you have Eclipse installed already, you must follow that guide to get the WPILib plugin).

### Cloning the project
Using the git tool of your choice, clone the project into a subfolder called sirius of your Eclipse workspace (for example C:\Users\YOUR_USERNAME\workspace\sirius). This folder needs to be named sirius (all lowercase) so that RobotBuilder will write changes to the repository and not a new project.

Through the git command line, the command would be as follows, with "master" replaced by the name of the branch you want to clone and the path replaced with the path to your workspace:

`git clone git@github.com:frc-862/SummerSirius.git -b training C:\Users\Marcus\workspace\sirius`

### Verifying environment
To ensure that the project will compile fine on your system, you can use the verification script included in the project. For Windows, this script is called test.bat; for everything else, it is called test.sh. Double click this (on Windows at least) and see if it gives any errors. If it does not, then you are ready to go.

### Importing the project
In Eclipse, go to `File > Import > General > Existing Projects into Workspace` then under "Select Root Directory" find the sirius folder you cloned into. Finally, hit finish.