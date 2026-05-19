EvoHuskyLens
============

.. py:class:: EvoHuskyLens(channel, i2c=I2CA, address=0x32, timeout_ms=200, auto_reconnect=True)

   I2C driver for the HuskyLens vision sensor.

   .. py:method:: connected()

      Report whether the last communication sequence left the sensor connected.

      :returns: Boolean.

   .. py:method:: lastError()

      Read the last captured communication error.

      :returns: Error object or string, or ``None``.

   .. py:method:: lastSuccessTime()

      Read the timestamp of the last successful transaction.

      :returns: Millisecond tick value.

   .. py:method:: clearResults()

      Clear buffered vision results and counters.

      :returns: ``None``.

   .. py:method:: begin()
                  knock()

      Check communication with the HuskyLens.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: setTimeout(timeout_ms)

      Set request timeout in milliseconds.

      :returns: ``None``.

   .. py:method:: setAlgorithm(algorithm)

      Switch the HuskyLens recognition algorithm.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: forget()

      Clear learned data on the HuskyLens.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: isPro()

      Query whether the connected device reports Pro capability.

      :returns: Boolean.

   .. py:method:: request()
                  requestBlocks()
                  requestArrows()
                  requestLearned()
                  requestBlocksLearned()
                  requestArrowsLearned()
                  requestByID(id_)
                  requestBlocksByID(id_)
                  requestArrowsByID(id_)

      Request fresh results from the HuskyLens and update the internal result
      buffer.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: available()

      Count buffered results.

      :returns: Integer count.

   .. py:method:: read()

      Pop the next buffered result.

      :returns: Result dictionary, or ``None`` when no result is available.

   .. py:method:: readAll()

      Return all buffered results and clear the buffer.

      :returns: List of result dictionaries.

   .. py:method:: results()

      Return the current internal result list.

      :returns: List of result dictionaries.

   .. py:method:: count()
                  countLearnedIDs()
                  frameNumber()

      Read result metadata from the most recent request.

      :returns: Integer value.

   .. py:method:: isLearned()

      Check whether learned IDs are present in the latest response.

      :returns: Boolean.

   .. py:method:: getBlocks()
                  getArrows()
                  getBlocksByID(id_)
                  getArrowsByID(id_)

      Filter buffered results by type and optional ID.

      :returns: List of result dictionaries.

   .. py:method:: getFirstBlock()
                  getFirstArrow()

      Return the first buffered block or arrow result.

      :returns: Result dictionary, or ``None``.
