``EvoServo``
============

.. doxygenclass:: EvoServo
   :project: API

.. rubric:: Initialisation & Setup

.. doxygenfunction:: EvoServo::begin
   :project: API

.. doxygenfunction:: EvoServo::EvoServo(EvoX1EV2 &, ServoChannel, ServoType)
   :project: API

.. doxygenfunction:: EvoServo::EvoServo(ServoChannel, ServoType)
   :project: API

.. rubric:: Control Functions

.. doxygenfunction:: EvoServo::setPulse
   :project: API

.. doxygenfunction:: EvoServo::setRange
   :project: API

.. doxygenfunction:: EvoServo::write
   :project: API

.. doxygenfunction:: EvoServo::setPWM
   :project: API

.. note::

   Since EvoLib 2.0.0 the 360 degree position of the grey GeekServo is
   corrected: 360 now turns the full 360 degrees, so the same angle turns
   slightly further than before.
