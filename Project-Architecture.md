## Robot.java

Robot.java is the main file that controls the robot.
It extends a abstract class provided by WPILib and contains the methods that create and update the robot.

## RobotMap.java

RobotMap is a class that contains static constants that define the physical ports on the RoboRio that are used.
All other parts of the project use this to interact with the hardware.

## Subsystems

A subsystem is an abstraction on the hardware seperated by its function.
DriveTrain is subsystem that is used every year, every other subsystem changes based on the design.

Subsystems should only provide methods that interact with the hardware and no control code.

For example DriveTrain would contain the method `tankDrive(double left, double right)`, but it should not call it or control the motors in any other way.

## Commands

Commands focus on taking the user input or autonomous code and controlling the subsystems.
A command group could, for example, take the left and right Y values of the gamepad and use it to call `tankDrive` from the DriveTrain subsystem.
If it is an autonomous command it could use the same method to drive foreward for an amount of time.

Commands should never interact directly with the hardware, only with subsystems.

## Command Groups

A command group defines commands that are grouped together to run at once.

There is usually a teleop command group and an autonomous command group.

All a command group should do is add a parallel command.

## Hierarchy

Robot.java -> Command Group -> Commands -> Subsystems -> WPILib -> Hardware