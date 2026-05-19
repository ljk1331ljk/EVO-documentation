MicroPython Sensors
===================

The following frozen Python sensor modules are available in the ``EVOX1P`` and
``EVOX1E`` MicroPython firmware builds.

MicroPython ``EV3TouchSensor``
------------------------------

.. py:class:: EV3TouchSensor.EV3TouchSensor(port)

   EV3 touch sensor helper. ``Ev3TouchSensor`` is also frozen for compatibility
   with the older module spelling.

   .. py:method:: getButton()
                  isPressed()
                  isReleased()
                  waitForPress(debouncems=50)
                  waitForRelease(debouncems=50)
                  waitForBump(debouncems=50)

MicroPython ``EvoTriButton``
----------------------------

.. py:class:: EvoTriButton.EvoTriButton(pin)

   Three-button input helper.

   .. py:method:: getButton(button=0)
                  getButtonPressed()
                  waitForPress(button, debouncems=200)
                  waitForRelease(debouncems=200)
                  waitForBump(button, debouncems=200)

MicroPython ``EvoBattery``
--------------------------

.. py:class:: EvoBattery.EvoBattery()

   Battery monitor helper.

   .. py:method:: getBatteryVoltage()

.. py:function:: EvoBattery.getBatteryVoltage()

   Convenience function that reads the shared battery monitor.

MicroPython ``EvoColorSensor``
------------------------------

.. py:class:: EvoColorSensor.EvoColorSensor(channel, i2c=I2CA, address=0x29)

   TCS34725-style RGB color sensor helper.

   .. py:method:: setActive(enable=True)
                  isActive()
                  active(value=None)
                  getSensorId()
                  setIntegrationTime(ms)
                  getIntegrationTime()
                  setGain(gain)
                  getGain()
                  getRawRed()
                  getRawGreen()
                  getRawBlue()
                  getRawClear()
                  getRawRGB()
                  getRed()
                  getGreen()
                  getBlue()
                  getRGB()
                  getHSV()
                  getThreshold()
                  setThreshold(cycles=None, min_value=None, max_value=None)
                  interrupt(value=None)

MicroPython ``EvoTOF``
----------------------

.. py:class:: EvoTOF.EvoTOF(channel, i2c=I2CA, address=0x29, io_timeout_ms=300, auto_init=True)

   VL53L0X time-of-flight distance sensor helper.

   .. py:method:: setTimeout(timeout_ms)
                  timeoutOccurred()
                  isInitialized()
                  getModelId()
                  getRevisionId()
                  setAddress(new_address)
                  setSignalRateLimit(limit_mcps)
                  getSignalRateLimit()
                  init()
                  readRangeSingleMillimeters()
                  readRangeContinuousMillimeters()
                  read_mm()
                  getDistance()
                  distance()
                  startContinuous(period_ms=0)
                  stopContinuous()
                  readContinuousMM()
                  debug()
                  getMeasurementTimingBudget()
                  setMeasurementTimingBudget(budget_us)
                  getVcselPulsePeriod(type)
                  setVcselPulsePeriod(type, period_pclks)

MicroPython ``EvoIMU``
----------------------

.. py:class:: EvoIMU.EvoIMU(channel, i2c=I2CA, address=0x28)

   BNO055 IMU helper.

   .. py:method:: resetHeading()
                  getRelativeHeading()
                  getEuler()
                  getEulerX()
                  getEulerY()
                  getEulerZ()

MicroPython ``EvoLineLeader``
-----------------------------

.. py:class:: EvoLineLeader.EvoLineLeader(channel, i2c=I2CA, address=0x10)

   LineLeader sensor helper.

   .. py:method:: readPosition(position)
                  setOversamplingRatio(ratio)
                  getOversamplingRatio()
                  readAll()

MicroPython ``EvoHuskyLens``
----------------------------

.. py:class:: EvoHuskyLens.EvoHuskyLens(channel, i2c=I2CA, address=0x32, timeout_ms=200, keep_last_on_fail=True, auto_reconnect=True)

   HuskyLens AI vision sensor helper.

   .. py:method:: connected()
                  lastError()
                  lastSuccessTime()
                  clearResults()
                  begin()
                  knock()
                  setTimeout(timeout_ms)
                  setAlgorithm(algorithm)
                  forget()
                  isPro()
                  request()
                  requestBlocks()
                  requestArrows()
                  requestLearned()
                  requestBlocksLearned()
                  requestArrowsLearned()
                  requestByID(id_)
                  requestBlocksByID(id_)
                  requestArrowsByID(id_)
                  available()
                  read()
                  readAll()
                  results()
                  count()
                  countLearnedIDs()
                  frameNumber()
                  isLearned()
                  getBlocks()
                  getArrows()
                  getFirstBlock()
                  getFirstArrow()
                  getBlocksByID(id_)
                  getArrowsByID(id_)

.. rubric:: HuskyLens Algorithms

``ALGORITHM_FACE_RECOGNITION``, ``ALGORITHM_OBJECT_TRACKING``,
``ALGORITHM_OBJECT_RECOGNITION``, ``ALGORITHM_LINE_TRACKING``,
``ALGORITHM_COLOR_RECOGNITION``, ``ALGORITHM_TAG_RECOGNITION`` and
``ALGORITHM_OBJECT_CLASSIFY``.
