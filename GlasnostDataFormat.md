# Glasnost data format

The Glasnost data set stores two files for each test run: a log file (.log) and a pcap trace file (.dump.gz).
## Log files

The log file from the measurement server contains the meta data from the performed test. It logs the communication between the client and server part of the test and what exact transfer was run at what time. This file also logs the throughput of the individual measurements as seen by the client and the server. Finally, errors are logged to this file. Each line is prefixed with a timestamp in milliseconds.

There are two versions of the Glasnost log file.
### Log files: version 1

Version 1 only contains data from our BitTorrent? test. Each measurement flow is prefixed by a line starting with

    Received: bt

These lines are unique for version 1 of the Glasnost test. They also define the direction of the measurement transfer (upstream or downstream; this is from the server's perspective. Downstream means that the server acts as a BitTorrent? downloader), the TCP port used, and the duration of the transfer. Results of the transfer are logged to this file as well, e.g.:

    1271744978639 Resets: 0 ; Resets sent: 1
    1271744978639 Transfered 100800 bytes in 21.000 seconds: 38400 bps
    1271744978639 Client: Transfered 165587.0 bytes in 20.013 seconds: 66191.77534602508 bps

The first line logs the number of TCP reset packets sent and received by the server. The second line outputs the throughput measurement of the server, i.e., the bytes sent by the server. The third line logs the throughput of the data sent by the client.
### Log files: version 2

Version 2 can contain tests for a number of application tests. Each measurement flow is prefixed by a line starting with

    Received: replay

The line will give the application protocol that was replayed, the port the transfer went on, and the duration of the transfer. Also, it specifies the role of the server, i.e., as a client or server. This is taken from the Glasnost test configuration file. Typically, the "client role" downloads data while the "server role" serves the data. Similarly to version 1, results of the transfer are logged to this file as well, e.g.:

    1271799885521 Resets received: 0 ; Resets sent: 0
    1271799885521 Transmitted 17 bytes and received 808840 bytes in 20.525 seconds: 7 315262 bps
    1271799885521 Client: Transferred 12500013 bytes and received 17 bytes in 19.526 seconds: 5121381.95226877 6.965072211410427 bps

The first line logs the number of TCP reset packets sent and received by the server. The second line outputs the throughput measurement of the server. This line contains the throughput for data sent and received (in this order) right after "seconds:" separated by a space. The third line logs the throughput of the data sent and received by the client. Both versions log additional information at the end of the transfer, including the Java version and the operating system of the user as given by the Java applet.
## Pcap files

A pcap trace file contains all packets exchanged by the server and the client during the test. Only the first 200 bytes of each packet is stored. Port 19981 is the command channel of the Glasnost test and packets that were captured on this port are not part of the measurement transfers and should be ignored. 