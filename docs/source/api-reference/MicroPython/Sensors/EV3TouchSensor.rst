EV3TouchSensor
==============

.. py:class:: EV3TouchSensor(pin)

   Digital touch sensor helper for an EV3-style touch input.

   .. py:method:: getButton()

      Read the raw input level from the touch sensor pin.

      :returns: ``1`` when the input is high, ``0`` when it is low.

   .. py:method:: isPressed()

      Check whether the touch sensor is currently pressed.

      :returns: Boolean ``True`` when pressed.

   .. py:method:: isReleased()

      Check whether the touch sensor is currently released.

      :returns: Boolean ``True`` when released.

   .. py:method:: waitForPress(debouncems=200)

      Block until the sensor is pressed, then wait for the debounce period.

      :returns: ``None``.

   .. py:method:: waitForRelease(debouncems=200)

      Block until the sensor is released, then wait for the debounce period.

      :returns: ``None``.

   .. py:method:: waitForBump(debouncems=200)

      Block until the sensor is pressed and released.

      :returns: ``None``.
