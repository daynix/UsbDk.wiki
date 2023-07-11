## Collecting logs from UsbDk driver

The main source is [Tracing.txt](https://github.com/daynix/UsbDk/blob/master/Documentation/Tracing.txt)

Usually the easiest is tracing using [logman](https://github.com/daynix/UsbDk/blob/master/Tools/Trace/UsbDkLogman.bat) and parsing using tracefmt.exe

Binaries of tracefmt.exe are part of WDK, they are attached here: [amd64](https://github.com/daynix/UsbDk/files/12017067/tracefmt-x64.zip) and [x86](https://github.com/daynix/UsbDk/files/12017082/tracefmt-x86.zip)

Alternative batch file that records the ETL and then parses it using TMF or PDB is [here](https://github.com/daynix/UsbDk/files/12017214/UsbDkTrace.cmd.txt), the best is to place it under '%programfiles%\UsbDk Runtime Library' together with tracefmt.exe





