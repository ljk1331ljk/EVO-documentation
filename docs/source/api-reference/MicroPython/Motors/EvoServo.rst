MicroPython ``EvoServo``
========================

.. py:class:: EvoServo.EvoServo(port, servo_type=DEFAULT, gpio_freq=50)

   Frozen Python servo helper. ``port`` selects a servo port constant or GPIO.
   Constructor returns a new servo object.

.. note::

   The EvolutionX1E V4.0 has four servo ports, ``SERVO1`` to ``SERVO4``,
   driven directly from the ESP32. It has no PCA9685, so ``setPWM()`` applies to
   the EVOX1P and EVOX1E only.

.. py:method:: EvoServo.setPulse(min_pulse, max_pulse)

   Set the pulse-width range in microseconds. Returns ``None``.

.. py:method:: EvoServo.getMinPulse()
               EvoServo.getMaxPulse()

   Return the configured minimum or maximum pulse width in microseconds.

.. py:method:: EvoServo.getPulse()

   Return ``(min_pulse, max_pulse)``.

.. py:method:: EvoServo.setRange(min_range, max_range)

   Set the logical position range mapped by ``write()``. Returns ``None``.

.. py:method:: EvoServo.getMinRange()
               EvoServo.getMaxRange()

   Return the configured logical minimum or maximum position.

.. py:method:: EvoServo.getRange()

   Return ``(min_range, max_range)``.

.. py:method:: EvoServo.getPort()

   Return the port passed to the constructor.

.. py:method:: EvoServo.getType()

   Return the servo type constant.

.. py:method:: EvoServo.getPosition()

   Return the last logical position written with ``write()``.

.. py:method:: EvoServo.isGPIO()

   Return ``True`` if the servo is driven directly by GPIO PWM, or ``False`` if
   it uses an Evo servo/PCA9685 channel.

.. py:method:: EvoServo.write(pos)

   Map ``pos`` from the logical range to a pulse width and write it to the
   servo. Returns ``None``.

.. py:method:: EvoServo.setPWM(on, off)

   Write raw PCA9685 ``on`` and ``off`` counts for servo-port backed outputs.
   Returns ``None``.

.. py:method:: EvoServo.deinit()

   Release PWM resources or stop the servo channel. Returns ``None``.

.. rubric:: Constants

``SERVO1`` through ``SERVO8``
   Servo port constants.

``SG90``, ``GEEK_SERVO_360_GREY``, ``GEEK_SERVO_360_ORANGE``, ``GEEK_SERVO_CONTINUOUS`` and ``DEFAULT``
   Servo preset constants.
