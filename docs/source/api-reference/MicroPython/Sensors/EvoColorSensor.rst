EvoColorSensor
==============

.. py:class:: EvoColorSensor(channel, i2c=I2CA, address=0x29)

   Driver for the Evo color sensor on an I2C multiplexer channel.

   .. py:method:: setActive(enable=True)

      Enable or disable the color sensor.

      :returns: ``None``.

   .. py:method:: isActive()

      Report the cached active state.

      :returns: Boolean.

   .. py:method:: active(value=None)

      Combined getter and setter for the active state.

      :returns: Current active state when ``value`` is ``None``; otherwise
         ``None`` after updating the state.

   .. py:method:: getSensorId()

      Read the sensor identification register.

      :returns: Integer sensor ID.

   .. py:method:: setIntegrationTime(ms)

      Set the RGBC integration time in milliseconds.

      :returns: The integration time stored by the driver.

   .. py:method:: getIntegrationTime()

      Read the cached integration time.

      :returns: Integration time in milliseconds.

   .. py:method:: setGain(gain)

      Set the closest supported gain for the sensor.

      :returns: Selected gain value.

   .. py:method:: getGain()

      Read the gain configured in the control register.

      :returns: Gain value.

   .. py:method:: getRawRed()
                  getRawGreen()
                  getRawBlue()
                  getRawClear()

      Read one raw color channel from the latest valid sample.

      :returns: Raw integer channel value.

   .. py:method:: getRawRGB()

      Read raw red, green and blue values.

      :returns: ``(red, green, blue)`` tuple of integers.

   .. py:method:: getRed()
                  getGreen()
                  getBlue()

      Read one normalized color channel.

      :returns: Integer from ``0`` to ``255``.

   .. py:method:: getRGB()

      Read normalized red, green and blue values.

      :returns: ``(red, green, blue)`` tuple with values from ``0`` to ``255``.

   .. py:method:: getHSV()

      Convert the normalized RGB sample to HSV.

      :returns: ``(hue, saturation, value)`` tuple.

   .. py:method:: getThreshold()

      Read the interrupt threshold registers.

      :returns: ``(cycles, min_value, max_value)`` tuple.

   .. py:method:: setThreshold(cycles=None, min_value=None, max_value=None)

      Update interrupt threshold values. Unspecified values keep their current
      register setting.

      :returns: ``None``.

   .. py:method:: interrupt(value=None)

      Get or set the color sensor interrupt enable bit.

      :returns: Current interrupt state when ``value`` is ``None``; otherwise
         ``None`` after updating the setting.
