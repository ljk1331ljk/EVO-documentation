MicroPython API
===============

The Evo MicroPython firmware is built for the ESP32-S3 based ``EVOX1P`` and
``EVOX1E`` boards. It includes the native ``evo`` C module, frozen Python
drivers, and board-specific ``pins`` constants.

.. grid:: 2 2 3 3
   :gutter: 2

   .. grid-item-card::
      :link: evo
      :link-type: doc

      **Native evo Module**

   .. grid-item-card::
      :link: Motors/EvoMotor
      :link-type: doc

      **EvoMotor**

   .. grid-item-card::
      :link: Motors/EvoMotorPair
      :link-type: doc

      **EvoMotorPair**

   .. grid-item-card::
      :link: Motors/EvoMecanum
      :link-type: doc

      **EvoMecanum**

   .. grid-item-card::
      :link: Motors/EvoServo
      :link-type: doc

      **EvoServo**

   .. grid-item-card::
      :link: Motors/EvoPWMDriver
      :link-type: doc

      **EvoPWMDriver**

   .. grid-item-card::
      :link: Sensors/EV3TouchSensor
      :link-type: doc

      **EV3TouchSensor**

   .. grid-item-card::
      :link: Sensors/EvoTriButton
      :link-type: doc

      **EvoTriButton**

   .. grid-item-card::
      :link: Sensors/EvoBattery
      :link-type: doc

      **EvoBattery**

   .. grid-item-card::
      :link: Sensors/EvoColorSensor
      :link-type: doc

      **EvoColorSensor**

   .. grid-item-card::
      :link: Sensors/EvoTOF
      :link-type: doc

      **EvoTOF**

   .. grid-item-card::
      :link: Sensors/EvoIMU
      :link-type: doc

      **EvoIMU**

   .. grid-item-card::
      :link: Sensors/EvoLineLeader
      :link-type: doc

      **EvoLineLeader**

   .. grid-item-card::
      :link: Sensors/EvoHuskyLens
      :link-type: doc

      **EvoHuskyLens**

   .. grid-item-card::
      :link: Display/EvoOLED
      :link-type: doc

      **EvoOLED**

   .. grid-item-card::
      :link: Controller/EvoGameController
      :link-type: doc

      **EvoGameController**

   .. grid-item-card::
      :link: Controller/EvoDownloadManager
      :link-type: doc

      **EvoDownloadManager**

   .. grid-item-card::
      :link: pins
      :link-type: doc

      **Board Pins**

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Native Module

   evo

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Motors

   Motors/EvoMotor
   Motors/EvoMotorPair
   Motors/EvoMecanum
   Motors/EvoServo
   Motors/EvoPWMDriver

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Sensors

   Sensors/EV3TouchSensor
   Sensors/EvoTriButton
   Sensors/EvoBattery
   Sensors/EvoColorSensor
   Sensors/EvoTOF
   Sensors/EvoIMU
   Sensors/EvoLineLeader
   Sensors/EvoHuskyLens

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Display

   Display/EvoOLED

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Controller & BLE

   Controller/EvoGameController
   Controller/EvoDownloadManager

.. toctree::
   :hidden:
   :maxdepth: 2
   :caption: Board

   pins
