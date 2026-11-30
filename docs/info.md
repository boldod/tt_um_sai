<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

It adds two 8-bit inputs

## How to test

Drive test values onto `ui_in` and `uio_in` in the simulation testbench (`test/tb.v` and `test/test.py`) or on the Tiny Tapeout demo board, then read the resulting sum on `uo_out` and check that it matches `A + B` modulo 256.

## External hardware

None
