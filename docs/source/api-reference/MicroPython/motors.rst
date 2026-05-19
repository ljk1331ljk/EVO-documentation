Motors & Servos
===============

The MicroPython firmware exposes native motor-control classes through
``import evo`` and a frozen Python servo helper through ``EvoServo``.

MicroPython ``EvoMotor``
------------------------

.. py:class:: evo.EvoMotor(port=evo.M1, type=evo.GENERICWITHENCODER, flip=False)

   Native motor object for one DC motor port. ``port`` is one of ``M1`` to
   ``M4``. ``type`` selects the encoder preset and counts-per-rotation value.
   ``flip`` reverses the effective port wiring and encoder direction.

   .. py:method:: run(power)
                  runPower(power)

      Drive the motor with raw PWM power. Positive and negative values select
      direction. ``run()`` is a compatibility alias for ``runPower()``.

   .. py:method:: runSpeed(target_dps)

      Run closed-loop speed control towards ``target_dps`` degrees per second.

   .. py:method:: runTime(dps, seconds)

      Run closed-loop speed control for ``seconds`` seconds, then stop.

   .. py:method:: runAngle(dps, angle)

      Run until the encoder has moved ``angle`` degrees. The sign of ``angle``
      selects direction; ``dps`` is treated as a magnitude.

   .. py:method:: brake()
                  coast()
                  hold()
                  setStopBehaviour(behaviour)
                  setStopBehavior(behaviour)

      Stop or configure stopping behaviour. ``behaviour`` is ``evo.COAST``,
      ``evo.BRAKE`` or ``evo.HOLD``.

   .. py:method:: getPosition()
                  resetPosition()
                  getAngle()
                  resetAngle()

      Read or reset encoder position. ``getPosition()`` returns counts;
      ``getAngle()`` returns degrees.

   .. py:method:: setCountsPerRotation(counts)
                  flipEncoderDirection()
                  updateSpeed()
                  getSpeed()
                  getSpeedCPS()
                  getSpeedDPS()
                  getPower()
                  setSpeedPID(kp, ki, kd)
                  setSpeedLimits(min_power, max_power)
                  resetSpeedControl()

      Configure encoder conversion and closed-loop speed control.

   .. py:method:: enableAllMotors()
                  disableAllMotors()
                  enableAll()
                  disableAll()
                  deinit()

      Control the shared motor driver line where supported and release motor
      resources.

MicroPython ``EvoMotorPair``
----------------------------

.. py:class:: evo.EvoMotorPair(m1, m2)

   Native synchronized two-motor drive object. ``m1`` and ``m2`` are
   :class:`evo.EvoMotor` instances.

   .. py:method:: setStartSpeed(speed)
                  setEndSpeed(speed)
                  setAcceleration(acceleration)
                  getAcceleration()
                  setDeceleration(deceleration)
                  getDeceleration()
                  setAccelerationProfile(profile)
                  getAccelerationProfile()
                  setStopBehaviour(behaviour)
                  setStopBehavior(behaviour)
                  setSyncPID(kp, ki, kd)
                  getSyncPID()

      Configure ramping, stop behaviour and encoder synchronization.

   .. py:method:: move(left_dps, right_dps)
                  moveSpeed(left_dps, right_dps)
                  movePower(left_power, right_power)
                  moveDegrees(left_dps, right_dps, degrees, stopBehavior=None)
                  runDegrees(left_dps, right_dps, degrees, stopBehavior=None)
                  moveTime(left_dps, right_dps, time_ms, slowdown_ms=200, stopBehavior=None)

      Run continuous, distance-based or timed pair movement.

   .. py:method:: hold()
                  brake()
                  coast()
                  stop(stopBehavior=evo.BRAKE)
                  resetAngle()
                  isBusy()
                  deinit()

      Stop, reset or query the pair.

MicroPython ``EvoMecanum``
--------------------------

.. py:class:: evo.EvoMecanum(frontLeft, frontRight, rearLeft, rearRight)

   Native synchronized four-motor mecanum drive object. All arguments are
   :class:`evo.EvoMotor` instances.

   .. py:method:: setStartSpeed(speed)
                  setEndSpeed(speed)
                  setAcceleration(acceleration)
                  getAcceleration()
                  setDeceleration(deceleration)
                  getDeceleration()
                  setAccelerationProfile(profile)
                  getAccelerationProfile()
                  setStopBehavior(behaviour)
                  setStopBehaviour(behaviour)
                  setSyncPID(kp, ki, kd)
                  getSyncPID()

      Configure ramping, stop behaviour and wheel synchronization.

   .. py:method:: move(x_dps, y_dps, turn_dps)
                  moveSpeed(x_dps, y_dps, turn_dps)
                  movePower(x_power, y_power, turn_power)
                  moveDegrees(x_dps, y_dps, turn_dps, degrees, stopBehavior=None)
                  runDegrees(x_dps, y_dps, turn_dps, degrees, stopBehavior=None)
                  moveTime(x_dps, y_dps, turn_dps, time_ms, slowdown_ms=200, stopBehavior=None)
                  runTime(x_dps, y_dps, turn_dps, time_ms, slowdown_ms=200, stopBehavior=None)

      Run continuous, distance-based or timed mecanum movement. ``x`` is
      strafe, ``y`` is forward/back, and ``turn`` is rotation.

   .. py:method:: hold()
                  brake()
                  coast()
                  stop(stopBehavior=evo.BRAKE)
                  resetAngle()
                  isBusy()
                  deinit()

      Stop, reset or query the mecanum drive.

MicroPython ``EvoServo``
------------------------

.. py:class:: EvoServo.EvoServo(port, servo_type=DEFAULT, gpio_freq=50)

   Servo helper for global servo ports or GPIO-backed servo outputs.

   .. py:method:: setPulse(min_pulse, max_pulse)
                  getMinPulse()
                  getMaxPulse()
                  getPulse()
                  setRange(min_range, max_range)
                  getMinRange()
                  getMaxRange()
                  getRange()
                  getPort()
                  getType()
                  getPosition()
                  isGPIO()
                  write(pos)
                  setPWM(on, off)
                  deinit()

      Configure servo pulse ranges and write servo position or raw PWM values.

.. rubric:: Servo Constants

``SERVO1`` through ``SERVO8`` identify servo ports. ``SG90``,
``GEEK_SERVO_360_GREY``, ``GEEK_SERVO_360_ORANGE``,
``GEEK_SERVO_CONTINUOUS`` and ``DEFAULT`` identify supported servo presets.

MicroPython ``EvoPWMDriver``
----------------------------

.. py:class:: EvoPWMDriver.EvoPWMDriver(channel, i2c=I2CA, address=0x40, freq=100)

   Frozen Python PCA9685 PWM driver.

   .. py:method:: begin()
                  reset()
                  sleep()
                  wake()
                  isSleeping()
                  getAddress()
                  setPWMFreq(freq)
                  getPWMFreq()
                  setChannelPulseRange(pwm_channel, min_us, max_us)
                  getChannelPulseRange(pwm_channel)
                  setChannelAngleRange(pwm_channel, min_angle, max_angle)
                  getChannelAngleRange(pwm_channel)
                  setPWM(pwm_channel, on, off)
                  getPWM(pwm_channel)
                  setDuty(pwm_channel, duty)
                  getDuty(pwm_channel)
                  setPulse(pwm_channel, pulse_us)
                  getPulse(pwm_channel)
                  setAngle(pwm_channel, angle)
                  stop(pwm_channel)
                  off(pwm_channel)
                  allOff()
                  allOn()

      Configure frequency and drive PWM channels. Channels are exposed as
      ``CH0`` through ``CH15``.
