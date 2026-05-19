EvoGameController
=================

.. py:class:: EvoGameController(ble=None, debug=False)

   BLE gamepad reader for Evo controller input.

   .. py:method:: set_debug(enabled)

      Enable or disable debug logging.

      :returns: ``None``.

   .. py:method:: isConnected()

      Check whether a controller is connected.

      :returns: Boolean.

   .. py:method:: latest_raw()

      Read the latest raw controller packet.

      :returns: Raw bytes-like packet, or ``None`` before a packet is received.

   .. py:method:: isPressed(mask)

      Test whether a button bit mask is currently active.

      :returns: Boolean.

   .. py:method:: getLX()
                  getLY()
                  getRX()
                  getRY()

      Read the normalized left or right stick axis.

      :returns: Floating-point axis value, typically from ``-1.0`` to ``1.0``.

   .. py:method:: getLT()
                  getRT()

      Read the normalized trigger value.

      :returns: Floating-point value from ``0.0`` to ``1.0``.

   .. py:method:: state()

      Return the current decoded controller state.

      :returns: Dictionary containing connection state, axes, triggers and
         button bits.

   .. py:method:: begin(timeout_ms=5000)
                  begin_by_name(name_pattern, match=..., timeout_ms=5000)
                  begin_by_address(addr_type, addr, timeout_ms=5000)

      Scan for and connect to a BLE controller.

      :returns: ``True`` on success, otherwise ``False``.

   .. py:method:: disconnect()

      Disconnect from the active controller if one is connected.

      :returns: ``None``.

   .. py:method:: update()

      Process pending BLE state and decode the latest input packet.

      :returns: ``True`` when still connected and updated successfully, otherwise
         ``False``.

   .. py:method:: calibrate()

      Calibrate stick center values from the latest raw controller packet.

      :returns: ``True`` when calibration data was available, otherwise
         ``False``.
