MicroPython Controller & BLE
============================

MicroPython ``EvoGameController``
---------------------------------

.. py:class:: EvoGameController.EvoGameController(ble=None, debug=False)

   BLE HID game controller helper.

   .. py:method:: set_debug(enabled)
                  isConnected()
                  latest_raw()
                  isPressed(mask)
                  getLX()
                  getLY()
                  getRX()
                  getRY()
                  getLT()
                  getRT()
                  state()
                  begin(timeout_ms=5000)
                  begin_by_name(name_pattern, match=1, timeout_ms=5000)
                  begin_by_address(addr_type, addr, timeout_ms=5000)
                  disconnect()
                  update()
                  calibrate()

.. rubric:: Button Constants

``BTN_A``, ``BTN_B``, ``BTN_X``, ``BTN_Y``, ``BTN_L1``, ``BTN_R1``,
``BTN_L2``, ``BTN_R2``, ``BTN_SELECT``, ``BTN_START``, ``BTN_UP``,
``BTN_RIGHT``, ``BTN_DOWN`` and ``BTN_LEFT``.

.. rubric:: Hat Constants

``HAT_NEUTRAL``, ``HAT_UP``, ``HAT_RIGHT``, ``HAT_DOWN`` and ``HAT_LEFT``.

MicroPython ``EvoDownloadManager``
----------------------------------

.. py:function:: EvoDownloadManager.start(name=None, adv_interval_us=None, debug=None, ack_every=None, sensor_streaming=None, sensor_tick_ms=None)
                 EvoDownloadManager.stop()
                 EvoDownloadManager.auto_start()
                 EvoDownloadManager.status()
                 EvoDownloadManager.cli(cmd=None)

   Start, stop or inspect the BLE download manager.

.. py:function:: EvoDownloadManager.config_get()
                 EvoDownloadManager.config_set(**kwargs)
                 EvoDownloadManager.enable_persistent(on=True)
                 EvoDownloadManager.set_name_persistent(name)
                 EvoDownloadManager.set_ack_every_persistent(n=1)
                 EvoDownloadManager.sensor_streaming_persistent(on=True)
                 EvoDownloadManager.set_sensor_tick_persistent(ms=50)

   Read or update persistent download-manager settings.

.. py:function:: EvoDownloadManager.console_write(text, stream="stdout")
                 EvoDownloadManager.console_print(*args, sep=" ", end="\\n", stream="stdout")

   Write text to the BLE console stream.

.. py:class:: EvoDownloadManager.EvoDownloadManager(name="Evo", debug=False)

   BLE file-transfer, console and sensor-stream manager.

   .. py:method:: start_advertising()
                  stop_advertising()
                  set_name(name)
                  console_write(text, stream="stdout")

      Control BLE advertising and console output.
