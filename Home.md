| Method | description | arguments | example |
| --- | --- | --- | --- |
| activate_motor(motor_number, power) | activates specified motor at specified power level (negative power level will make the motor spin in reverse) | arg1: motor number (int) </br> arg2: motor power (int) | set motor 1 to 20%: <pre>c.activate_motor(1, 20)</pre>
| move_forwards(power) | activates the two side motors to make the vehicle move forwards (negative power to move backwards) | arg1: motor power (-100 to 100 int)| 20% speed forwards: <pre>c.move_forwards(20)</pre> |
| descend(power) | toggles the four corner motors to make the vehicle descend (negative power to assend) | arg1: motor power (-100 to 100 int) | ascend at 20% speed: <pre>c.descend(-20) |
| rotate(power) | activates the front and back motor for clockwise rotation (negative for counter-clockwise) | arg1: motor power (-100 to 100 int) | rotate counter-clockwise at full speed: <pre>c.rotate(-100)</pre> |
| stop_all() | stops all motors. Note: specific groups of motors can be stopped by running the previous methods with 0 power. | none | stop all motors: <pre>c.stop_all()</pre> |