MicroPython ``EvoPWMDriver``
============================

.. py:class:: EvoPWMDriver.EvoPWMDriver(channel, i2c=I2CA, address=0x40, freq=100)

   Frozen Python PCA9685 PWM driver. Constructor returns a driver object for
   the selected I2C multiplexer channel.

.. py:method:: EvoPWMDriver.begin()

   Initialise the PCA9685 and apply the configured frequency. Returns ``None``.

.. py:method:: EvoPWMDriver.reset()

   Reset the PCA9685 mode registers. Returns ``None``.

.. py:method:: EvoPWMDriver.sleep()
               EvoPWMDriver.wake()

   Put the PCA9685 to sleep or wake it again. Returns ``None``.

.. py:method:: EvoPWMDriver.isSleeping()

   Return ``True`` if the PCA9685 sleep bit is set, otherwise ``False``.

.. py:method:: EvoPWMDriver.getAddress()

   Return the I2C address used by the driver.

.. py:method:: EvoPWMDriver.setPWMFreq(freq)

   Set the output PWM frequency in hertz. Returns ``None``.

.. py:method:: EvoPWMDriver.getPWMFreq()

   Return the configured PWM frequency in hertz.

.. py:method:: EvoPWMDriver.setChannelPulseRange(pwm_channel, min_us, max_us)

   Set servo pulse limits for one channel in microseconds. Returns ``None``.

.. py:method:: EvoPWMDriver.getChannelPulseRange(pwm_channel)

   Return ``(min_us, max_us)`` for the channel.

.. py:method:: EvoPWMDriver.setChannelAngleRange(pwm_channel, min_angle, max_angle)

   Set angle limits for one channel. Returns ``None``.

.. py:method:: EvoPWMDriver.getChannelAngleRange(pwm_channel)

   Return ``(min_angle, max_angle)`` for the channel.

.. py:method:: EvoPWMDriver.setPWM(pwm_channel, on, off)

   Set raw PCA9685 ``on`` and ``off`` counts for a channel. Returns ``None``.

.. py:method:: EvoPWMDriver.getPWM(pwm_channel)

   Return ``(on, off)`` raw counts for a channel.

.. py:method:: EvoPWMDriver.setDuty(pwm_channel, duty)

   Set a duty ratio for a channel. Returns ``None``.

.. py:method:: EvoPWMDriver.getDuty(pwm_channel)

   Return the channel duty ratio as a float.

.. py:method:: EvoPWMDriver.setPulse(pwm_channel, pulse_us)

   Set a high pulse width in microseconds. Returns ``None``.

.. py:method:: EvoPWMDriver.getPulse(pwm_channel)

   Return the current pulse width in microseconds.

.. py:method:: EvoPWMDriver.setAngle(pwm_channel, angle)

   Map ``angle`` through the channel angle and pulse ranges and write the
   resulting PWM pulse. Returns ``None``.

.. py:method:: EvoPWMDriver.stop(pwm_channel)
               EvoPWMDriver.off(pwm_channel)

   Turn a channel fully off. Returns ``None``.

.. py:method:: EvoPWMDriver.allOff()

   Turn all channels off. Returns ``None``.

.. py:method:: EvoPWMDriver.allOn()

   Turn all channels fully on. Returns ``None``.

.. rubric:: Constants

``CH0`` through ``CH15`` identify PCA9685 channels.
