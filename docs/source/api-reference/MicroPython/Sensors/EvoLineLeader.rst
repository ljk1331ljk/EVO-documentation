EvoLineLeader
=============

.. py:class:: EvoLineLeader(channel, i2c=I2CA, address=0x10)

   Eight-position line sensor reader for the Evo line leader board.

   .. py:method:: readPosition(position)

      Read one line-sensor position.

      :param int position: Position index supported by the board.
      :returns: Integer reflected reading inverted from the device value, or
         ``0`` if the position is invalid or unavailable.

   .. py:method:: setOversamplingRatio(ratio)

      Set the oversampling ratio register.

      :returns: ``None``.

   .. py:method:: getOversamplingRatio()

      Read the active oversampling ratio.

      :returns: Integer ratio value, or ``0`` on read error.

   .. py:method:: readAll()

      Read all line positions.

      :returns: Tuple of eight integer readings.
