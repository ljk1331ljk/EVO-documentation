EvoIMU
======

.. py:class:: EvoIMU(channel, i2c=I2CA, address=0x28)

   BNO055-style IMU helper that exposes Euler heading data.

   .. py:method:: resetHeading()

      Store the current heading as the zero point for relative heading.

      :returns: ``None``.

   .. py:method:: getRelativeHeading()

      Read heading relative to the last reset, tracking rotations across wrap.

      :returns: Floating-point heading in degrees.

   .. py:method:: getEuler()

      Read the Euler orientation registers.

      :returns: ``(x, y, z)`` tuple in degrees.

   .. py:method:: getEulerX()
                  getEulerY()
                  getEulerZ()

      Read one Euler axis.

      :returns: Floating-point angle in degrees.
