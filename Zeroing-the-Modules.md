# Zeroing the Modules

Go into the `Constants` and go into the `SwerveConstants` under `DevelopmentBotConstants`. Then find the modules, usually labeled `Mod0`, `Mod1`, `Mod2`, and `Mod3`. These are the Front Left, Front Right, Back Left, and Back Right modules respectively. The `angleOffset` field contains the modules' current offsets in degrees.

Put the robot on blocks or support it some way so that its wheels do not touch the ground. Align the wheels straight using a straight beam so that all of the bevel gears are facing left if you are looking at the front of the robot. (The front of the robot is the closest side to you.)

Look into NetworkTables and find the `/SwerveDriveSubsystem/Raw CANCoder Angles` field. It should be a list of doubles. Copy these numbers into a text editor or something so they stop changing once your wheels are aligned. Then, replace the modules' current offsets with these new ones. They should be in order from `Mod0` up to `Mod3`.

Finally deploy and the modified code and make sure the wheels drive straight. Then, drive the robot around and make sure it is driving well. Commit the changes with git and then push to GitHub.