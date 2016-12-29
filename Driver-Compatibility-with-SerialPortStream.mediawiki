This section is intended to capture some of the quirks and behaviours of serial drivers. The SerialPortStream implementation is very reliant on how the Operating System behaves and how individual drivers behave.

= Windows =
== Prolific ==
I recommend always using the most recent version of the driver. Some USB serial port adapters come with outdated drivers that often cause Blue Screen crashes.

=== Asynchronous Settings for PL2303HX ===
Data corruption can occur when using synchronous settings with the PL2303 drivers (observed with the first implementation in 2010). The code block below should block until data arrives and if data is already in the buffer, it should return immediately. However, using loop back devices showed the data to be corrupted (it appeared interleaved) indicating an issue in the driver.

 // Non-asynchronous behaviour
 timeouts.ReadIntervalTimeout = -1;
 timeouts.ReadTotalTimeoutConstant = 0;
 timeouts.ReadTotalTimeoutMultiplier = 0;

The solution is to use read interval time outs. This block hasn't been tested with the newer PL2303RA chip sets that have working drivers for Windows 8 and later, as the workaround to have different settings is also compatible with all current drivers.

 timeouts.ReadIntervalTimeout = 10;
 timeouts.ReadTotalTimeoutConstant = 100;
 timeouts.ReadTotalTimeoutMultiplier = 0;

== Future Technology Devices International (FTDI) ==

== Com 0 Com ==
For Windows, [http://com0com.sourceforge.net/ com0com] is the software driver that is used often to test SerialPortStream from Windows XP to Windows 10 (1607). The Windows [https://msdn.microsoft.com/en-us/library/system.io.ports.serialport(v=vs.110).aspx SerialPort] class will only work with COMx interfaces, not names such as CNCA0. This implementation will work with CNCA0, etc.

=== Parity Test Cases Fail ===
This driver is based on bytes, not individual bits, so some of the test cases will fail with this driver as we send 8-bit data to be received using a configuration of 7-bit data with parity. Naturally this will work with real serial ports as the data is indistinguishable.

= Linux =
== 16550A ==

== Prolific ==

== Future Technology Devices International (FTDI) ==

