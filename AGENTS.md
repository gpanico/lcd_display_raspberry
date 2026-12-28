# Agent guidance

- This project reads decoded shortwave/RTTY weather text and displays it on a Raspberry Pi I2C 20x4 LCD; `read.py`, `I2C_LCD_driver.py`, and `run` are the main workflow.
- Hardware access (I2C, audio/minimodem, and Raspberry Pi commands) is environment-specific. Do not run hardware-facing scripts as routine checks.
- Preserve the documented wiring, display geometry, and existing command-line workflow. Do not assume the display address or hardware is available.
- The README lists Python, `smbus`, and `minimodem` requirements. For Python edits, use syntax checks (`python3 -m py_compile`) where compatible; do not install system packages or access hardware without approval.
