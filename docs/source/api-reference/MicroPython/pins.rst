Board Pins
==========

Both boards freeze a module named ``pins`` from their board directory:

.. code-block:: python

   import pins

The ``pins`` module defines the physical pin, I2C bus, PWM channel and
motor-port mapping used by the shared MicroPython modules.

Common Constants
----------------

Both ``EVOX1P`` and ``EVOX1E`` provide:

``M1``, ``M2``, ``M3``, ``M4``, ``MOTOR_PORTS``, ``TACH11``, ``TACH12``,
``TACH21``, ``TACH22``, ``TACH31``, ``TACH32``, ``TACH41``, ``TACH42``,
``MOTOR11``, ``MOTOR12``, ``MOTOR21``, ``MOTOR22``, ``MOTOR31``,
``MOTOR32``, ``MOTOR41``, ``MOTOR42``, ``I2C1``, ``I2C2``, ``I2C3``,
``I2C4``, ``I2C5``, ``I2C6``, ``I2C7``, ``I2C8``, ``SDA0_PIN``,
``SCL0_PIN``, ``SDA1_PIN``, ``SCL1_PIN``, ``TCA9548A_ADDR``,
``SSD1309_ADDR``, ``SSD1309_CHANNEL``, ``BATTERY_CHARGER_ADDRESS``,
``PCA9685PW_ADDRESS``, ``I2CA`` and ``I2CB``.

``MOTOR_PORTS`` maps each logical motor port to the board-specific PCA9685 PWM
channels and encoder GPIOs used by ``evo.EvoMotor``.

``EVOX1P`` Constants
--------------------

``GPIO1A``, ``GPIO1B``, ``GPIO2A``, ``GPIO2B``, ``SERVO1``, ``SERVO2``,
``SERVO3``, ``SERVO4``, ``BUZZER_PIN``, ``BUTTON_L_PIN``, ``BUTTON_C_PIN``,
``BUTTON_R_PIN``, ``NSLEEP_PIN``, ``BOOT_LED_PIN`` and ``SHUTDOWN_PIN``.

``EVOX1E`` Constants
--------------------

``S11``, ``S12``, ``S21``, ``S22``, ``S31``, ``S32``, ``S41``, ``S42``,
``S1``, ``S2``, ``S3``, ``S4``, ``GPIO1``, ``GPIO2``, ``GPIO3``, ``GPIO4``,
``GPIO5``, ``GPIO6``, ``GPIO7``, ``GPIO8``, ``SERVO1``, ``SERVO2``,
``SERVO3``, ``SERVO4``, ``SERVO5``, ``SERVO6``, ``SERVO7``, ``SERVO8``,
``BUZZER_PIN``, ``BUTTON_PIN`` and ``NEOPIXEL_PIN``.

``I2CDevice``
-------------

.. py:class:: I2CDevice.I2CDevice(name)

   Shared TCA9548A I2C multiplexer helper. ``name`` is normally ``"I2CA"`` or
   ``"I2CB"``.

   .. py:method:: switch_channel(channel)
                  scan()
                  scan_channel(channel)
                  writeto(channel, address, data)
                  readfrom(channel, address, nbytes)
                  readfrom_mem(channel, address, memaddr, nbytes)
                  writeto_mem(channel, address, memaddr, data)

      Select I2C multiplexer channels and proxy I2C bus operations.

.. py:data:: I2CDevice.I2CA
             I2CDevice.I2CB

   Shared I2C bus helper instances.
