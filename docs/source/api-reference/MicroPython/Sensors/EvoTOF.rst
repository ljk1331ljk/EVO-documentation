EvoTOF
======

.. py:class:: EvoTOF(channel, i2c=I2CA, address=0x29, io_timeout_ms=300, auto_init=True)

   Time-of-flight distance sensor driver for a VL53L0X-compatible sensor.

   .. py:method:: setTimeout(timeout_ms)

      Set the sensor I/O timeout in milliseconds.

      :returns: ``None``.

   .. py:method:: timeoutOccurred()

      Read and clear the timeout flag.

      :returns: Boolean.

   .. py:method:: isInitialized()

      Check whether initialisation completed.

      :returns: Boolean.

   .. py:method:: getModelId()
                  getRevisionId()

      Read the model or revision identification register.

      :returns: Integer register value.

   .. py:method:: setAddress(new_address)

      Change the sensor I2C address used by the driver.

      :returns: ``None``.

   .. py:method:: setSignalRateLimit(limit_mcps)

      Set the signal rate limit in mega counts per second.

      :returns: ``True`` when the limit was accepted, otherwise ``False``.

   .. py:method:: getSignalRateLimit()

      Read the configured signal rate limit.

      :returns: Floating-point MCPS value.

   .. py:method:: init(io_2v8=True)

      Initialise sensor registers and calibration.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: readRangeSingleMillimeters()
                  readRangeContinuousMillimeters()

      Read distance in millimeters using single-shot or continuous mode.

      :returns: Integer distance in millimeters, or ``65535`` on timeout/failure.

   .. py:method:: read_mm()
                  getDistance()
                  distance()

      Read distance with timeout sentinel converted to Python ``None``.

      :returns: Integer distance in millimeters, or ``None``.

   .. py:method:: startContinuous(period_ms=0)

      Start continuous ranging.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: stopContinuous()

      Stop continuous ranging.

      :returns: ``None``.

   .. py:method:: readContinuousMM()

      Read a continuous-mode distance sample.

      :returns: Integer distance in millimeters, or ``None``.

   .. py:method:: debug()

      Return key diagnostic values from the driver and device registers.

      :returns: Dictionary.

   .. py:method:: getMeasurementTimingBudget()

      Read the active timing budget.

      :returns: Timing budget in microseconds.

   .. py:method:: setMeasurementTimingBudget(budget_us)

      Set the timing budget.

      :returns: ``True`` when the budget could be applied, otherwise ``False``.

   .. py:method:: getVcselPulsePeriod(period_type)

      Read the pre-range or final-range VCSEL pulse period.

      :returns: Pulse period in PCLKs, or ``255`` for an invalid type.

   .. py:method:: setVcselPulsePeriod(period_type, period_pclks)

      Set the pre-range or final-range VCSEL pulse period.

      :returns: ``True`` on success, otherwise ``False``.
