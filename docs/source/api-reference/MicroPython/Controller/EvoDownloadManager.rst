EvoDownloadManager
==================

.. py:class:: EvoDownloadManager(name="Evo", debug=False)

   BLE file download, console and sensor streaming service used by the Evo
   MicroPython firmware.

   .. py:method:: start_advertising(interval_us=None)

      Begin BLE advertising for the download service.

      :returns: ``None``.

   .. py:method:: stop_advertising()

      Stop BLE advertising.

      :returns: ``None``.

   .. py:method:: set_name(name)

      Update the advertised BLE name.

      :returns: ``None``.

   .. py:method:: console_write(text, stream="stdout")

      Send console text through the notify characteristic when connected.

      :returns: ``True`` if the message was queued/sent, otherwise ``False``.

Configuration Helpers
---------------------

.. py:function:: config_get()

   Load the persistent download manager configuration.

   :returns: Configuration dictionary.

.. py:function:: config_set(**kwargs)

   Update known configuration keys and write the config file.

   :returns: Updated configuration dictionary.

.. py:function:: enable_persistent(on=True)
                 set_name_persistent(name)
                 set_ack_every_persistent(n=1)
                 sensor_streaming_persistent(on=True)
                 set_sensor_tick_persistent(ms=50)

   Convenience helpers for common persistent settings.

   :returns: Updated configuration dictionary.

Runtime Helpers
---------------

.. py:function:: start(name=None, adv_interval_us=None, debug=None, ack_every=None, sensor_streaming=None, sensor_tick_ms=None)

   Create or reuse the shared service instance and start advertising.

   :returns: The active ``EvoDownloadManager`` instance.

.. py:function:: stop()

   Stop sensor streaming and advertising on the shared service instance.

   :returns: ``None``.

.. py:function:: auto_start()

   Start the service when persistent configuration has ``enabled`` set.

   :returns: The active service instance, or ``None`` when disabled.

.. py:function:: console_write(text, stream="stdout")

   Write text to the BLE console through the shared service.

   :returns: ``True`` when a service is running and accepts the write, otherwise
      ``False``.

.. py:function:: console_print(*args, sep=" ", end="\\n", stream="stdout")

   Format values like ``print()`` and forward them to ``console_write``.

   :returns: ``True`` when sent, otherwise ``False``.

.. py:function:: status()

   Read current service and configuration status.

   :returns: Dictionary.

.. py:function:: cli(cmd=None)

   Small command parser for status, enable/disable, naming, ACK and sensor
   streaming settings.

   :returns: Status dictionary for known commands, or an error dictionary for
      unknown commands.
