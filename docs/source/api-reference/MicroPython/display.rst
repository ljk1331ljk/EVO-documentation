MicroPython Display
===================

MicroPython ``EvoOLED``
-----------------------

.. py:class:: EvoOLED.EvoOLED(i2c, channel, addr=0x3c)

   SSD1309 OLED display helper.

   .. py:method:: write_cmd(cmd)
                  write_page(buf)
                  begin()
                  show()
                  clearDisplay()
                  drawDisplay()
                  poweron()
                  poweroff()
                  sleep(value)
                  setContrast(value)
                  invertDisplay(invert=True)
                  setFlipOrientation(flip=False, draw=True)
                  flipDisplayOrientation(flip=None)
                  setFontSize(size)
                  writeToDisplay(value, x, y, clear=False, draw=False)
                  writeLineToDisplay(value, line, clear=False, draw=False)
                  drawPixel(x, y, clear=False, draw=False)
                  drawLine(x0, y0, x1, y1, clear=False, draw=False)
                  drawRect(x, y, w, h, fill=False, clear=False, draw=False)
                  drawCircle(x, y, r, fill=False, draw=False)
                  drawTriangle(x0, y0, x1, y1, x2, y2, clear=False, draw=False)

      Write text, draw primitives and update the OLED display buffer.
