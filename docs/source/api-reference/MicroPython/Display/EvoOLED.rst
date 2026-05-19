EvoOLED
=======

.. py:class:: EvoOLED(i2c, channel, addr=0x3C)

   SSD1306-style 128 x 64 monochrome OLED display. ``EvoOLED`` subclasses
   ``framebuf.FrameBuffer``, so standard MicroPython framebuffer drawing methods
   are also available.

   .. py:method:: begin()

      Initialise the OLED controller, clear the buffer and draw the empty screen.

      :returns: ``True``.

   .. py:method:: show()
                  drawDisplay()

      Flush the framebuffer to the display.

      :returns: ``None``.

   .. py:method:: clearDisplay()

      Clear the framebuffer and update the display.

      :returns: ``None``.

   .. py:method:: poweron()
                  poweroff()

      Turn the panel output on or off.

      :returns: ``None``.

   .. py:method:: sleep(value)

      Put the display to sleep when ``value`` is truthy, or wake it when false.

      :returns: ``None``.

   .. py:method:: setContrast(value)

      Set display contrast. Values are clamped to ``0`` through ``255``.

      :returns: ``None``.

   .. py:method:: invertDisplay(invert=True)

      Enable or disable inverse display mode.

      :returns: ``None``.

   .. py:method:: setFlipOrientation(flip=False, draw=True)
                  flipDisplayOrientation(flip=None)

      Set or toggle the display orientation. When ``draw`` is true, or when
      using ``flipDisplayOrientation()``, the display is refreshed.

      :returns: ``None``.

   .. py:method:: setFontSize(size)

      Select the built-in bitmap font size. Unsupported sizes fall back to
      size ``7``.

      :returns: ``None``.

   .. py:method:: writeToDisplay(value, x, y, clear=False, draw=False)

      Draw text at a pixel position. ``clear`` clears the buffer first and
      ``draw`` flushes the display after drawing.

      :returns: ``None``.

   .. py:method:: writeLineToDisplay(value, line, clear=False, draw=False)

      Draw text at the start of a text line calculated from the selected font
      size.

      :returns: ``None``.

   .. py:method:: drawPixel(x, y, clear=False, draw=False)
                  drawLine(x0, y0, x1, y1, clear=False, draw=False)
                  drawRect(x, y, w, h, fill=False, clear=False, draw=False)
                  drawCircle(x, y, r, fill=False, clear=False, draw=False)
                  drawTriangle(x0, y0, x1, y1, x2, y2, clear=False, draw=False)

      Draw common primitives into the framebuffer. ``clear`` draws with color
      ``0`` instead of ``1``; ``draw`` refreshes the OLED after the operation.

      :returns: ``None``.
