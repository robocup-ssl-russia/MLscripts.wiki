To control robots you need to call function CRule() and write its result to the field "rul" of RP.Blue(numOfRobot) or RP.Yellow(numOfRobot) (for example: RP.Blue(1).rul = CRule(...))
Arguments of CRule(SpeedY, SpeedX, KickForward, SpeedR, KickUp) are:
* SpeedY - power for motors to move robot in Y axis of his coordinate system
* SpeedX - power for motors to move robot in X axis of his coordinate system
* KickForward - signal to robot that he has to kick the ball using straight line trajectory
* SpeedR - power for motors to rotate robot
* KickUp - signal to robot that he has to kick the ball using parabollic trajectory