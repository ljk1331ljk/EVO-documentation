EvoBattery
==========

.. py:class:: EvoBattery()

   Battery monitor for the Evo charger and voltage-sense IC.

   .. py:method:: getBatteryVoltage()

      Refresh the charger watchdog, enable the ADC and read the battery voltage.

      :returns: Battery voltage as a floating-point value in volts.

.. py:function:: getBatteryVoltage()

   Convenience function using the shared ``BATTERY`` instance.

   :returns: Battery voltage as a floating-point value in volts.
