MicroPython ``evo``
===================

Import the native Evo firmware module with:

.. code-block:: python

   import evo

The ``evo`` module is implemented in C and is available in both ``EVOX1P`` and
``EVOX1E`` MicroPython firmware builds.

System Functions
----------------

.. py:function:: evo_init(start_ble=True, console=True, max_chunk=160, debug=False)

   Initialise Evo runtime services. When ``start_ble`` is true, the firmware
   starts the frozen BLE/download service using the configured BLE name.
   ``console`` enables BLE console forwarding, ``max_chunk`` controls BLE
   transfer chunking where supported, and ``debug`` enables debug output.

   :returns: ``True`` when initialisation completes.

.. py:function:: log(*args, sep=" ", end="\\n", stream="stdout")

   Print a message to the serial console and forward the same text to the BLE
   console if it is running.

   :returns: ``None``.

Configuration Functions
-----------------------

.. py:function:: get_name()

   Read the configured board name.

   :returns: String name.

.. py:function:: get_ble_name()

   Read the BLE advertising name used by Evo services.

   :returns: String BLE name.

.. py:function:: get_wifi_name()

   Read the Wi-Fi name stored in Evo configuration.

   :returns: String Wi-Fi name.

.. py:function:: get_controller_type()

   Read the stored controller type.

   :returns: String controller type.

.. py:function:: get_config()

   Read the saved Evo configuration.

   :returns: Dictionary containing ``name``, ``ble_name``, ``wifi_name`` and
      ``controller_type``.

.. py:function:: set_name(name, reset=True)

   Update the saved board name. Names may contain letters, numbers, ``_`` and
   ``-``. By default the board resets after writing the configuration.

   :returns: ``True`` on success, otherwise ``False``.

.. py:function:: set_ble_name(name, reset=True)

   Update the saved BLE advertising name. By default the board resets after the
   value is written so the new name is used immediately.

   :returns: ``True`` on success, otherwise ``False``.

.. py:function:: set_wifi_name(name, reset=True)

   Update the saved Wi-Fi name. By default the board resets after writing the
   configuration.

   :returns: ``True`` on success, otherwise ``False``.

.. py:function:: set_controller_type(controller_type, reset=False)

   Store the expected controller type for runtime services.

   :returns: ``True`` on success, otherwise ``False``.

Constants
---------

.. rubric:: Motor Ports

``M1``, ``M2``, ``M3`` and ``M4``.

.. rubric:: Motor Types

``GENERICWITHENCODER``, ``GENERICWITHOUTENCODER``, ``EV3LargeMotor``,
``EV3MediumMotor``, ``GeekServoDCMotor``, ``ITERMK495``, ``ITERMK330``,
``ITERMK195``, ``EVOMotor300`` and ``EVOMotor100``.

.. rubric:: Stop Behaviour

``COAST``, ``BRAKE`` and ``HOLD``.

.. rubric:: Acceleration Profiles

``ACCEL_NONE``, ``ACCEL_TRAPEZOID`` and ``ACCEL_SCURVE``.

PWM Singleton
-------------

.. py:function:: EVOPWMDriver()

   Return the singleton native PWM driver object used by the motor module.

   :returns: The native ``EVOPWMDriver`` singleton.

.. py:class:: EVOPWMDriver
   :no-index:

   Native low-level PCA9685 PWM singleton.

   .. py:method:: freq([freq])

      Get or set the PWM frequency.

      :returns: Current frequency when called without an argument. When setting
         a frequency, returns ``None``.

   .. py:method:: pwm(channel, on, off)

      Set one PCA9685 channel with raw ``on`` and ``off`` counts.

      :returns: ``None``.
