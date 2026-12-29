Driving with the gyro
=====================

Since EvoLib 2.1.0 the robot keeps one absolute heading when it drives with the
gyro. It uses its wheel encoders until you set a gyro. After that
``straight()``, ``turn()``, ``arc()``, ``drive()``, ``angle()`` and ``hold()``
take the heading from the gyro.

.. code-block:: cpp

   EvoIMU imu(I2C4);

   // in setup(), with robot set up as an EvoMotorPair
   if (!robot.use_gyro(imu)) Serial.println(robot.last_error());
   robot.straight(250);
   robot.turn(90);
   robot.use_gyro(false);   // wheel encoders again

Each move starts from the heading where the last one should have ended, so small
errors do not add up: four times ``turn(90)`` aims at 360, and ``straight()``
first corrects what the turn before it left. The gyro is not reset between
moves.

A move starts from the heading that the robot has at that moment only:

* after ``reset()``, or with ``reset_gyro``, the last parameter of
  ``straight()``, ``turn()``, ``arc()``, ``arc_distance()`` and ``drive()``. It
  is off by default. When on, ``angle()`` becomes 0 before the move:
  ``robot.straight(250, Stop::HOLD, true, true);``
* after a move with the gyro turned off;
* after a turn or arc that did not finish, after ``drive()`` with a turn rate,
  after a move with motor power, and after ``stopAll()``.

If you turn the robot by hand between two moves, the next move turns it back.
Call ``reset()`` after you have put it down in a new place.
``imu.reset_heading()`` only changes what ``imu.heading()`` shows.

.. note::

   A function of your own that takes the gyro must take a reference,
   ``void drive(EvoIMU &imu)``, not a copy.

* Mount the gyro flat with its top up, and keep the robot still when it starts.
  ``imu.ready()`` tells when the gyro is calibrated.
* While the robot holds, it turns back when you turn it by hand. Use ``coast()``
  before you pick it up.
* A move ends with an error if the gyro stops answering for half a second, or if
  it disagrees with the wheels by far, for example because it is upside down.
