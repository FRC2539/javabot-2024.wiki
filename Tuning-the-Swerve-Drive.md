## Tuning Velocity

Change the PID values in the drive motor PID section in constants to all be 0, and change both PIDs in the PathPlanner `AutoBuilder` to all 0. Additionally, change the `angularVelocityCoefficient` to 0 and the `accelerationCoefficient` to 0. Make a straight path for the robot to follow that has as reasonably low as you can get the acceleration to go. Run the auto with a small `kV`, likely around 0.1, and see how it follows the path. Start increasing the `kS` until the robot starts accelerating relatively instantly on auto enable as opposed to waiting a few seconds. Then start increasing `kV` until the path is followed accurately.

## Tuning Acceleration

Do the same sort of tuning with the `accelerationCoefficient` in the `SwerveDriveSubsystem` as was done with the `kV` parameter. Change the PathPlanner path to have significantly more acceleration and make sure that it still follows the path properly.

This and the velocity was based on [2910 Jack in the Bot's feedforward tuning methods](https://www.chiefdelphi.com/t/team-2910-code-release-2023/443663/6). 

## Tuning Angular Velocity Coefficient

Make a drive command which drives the robot forward by default, or set the drive supplier for the forward joystick to always be something small but stable and forward. Tune the constant until spinning does not cause the robot to drift left or right significantly.

This was based on [2910 Jack in the Bot's twisting correction](https://www.chiefdelphi.com/t/team-2910-code-release-2023/443663/3). 