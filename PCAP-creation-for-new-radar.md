If you are not a software developer, but are able to supply capture data from a new radar (or a radar whose support is incomplete or buggy), you can help by creating PCAP and MP4 files.

Prerequisites 
1. A computer running any operating system that supports `tcpdump` or `Wireshark` that can generate PCAP files.
2. A computer that can run `log_to_network` (not necessarily the same).
3. Some device or software to control the radar, for instance a chart plotter (MFD).
4. A way to record the output of the chart plotter, for instance a computer running remote viewing software, or a mobile phone that records the MFD screen via the Camera app.

The basic idea is that you run through a scenario with two outputs: a PCAP file that captures what happens on the network, with data in there that logs when something is instigated, and an MP4 file that captures the action done on the MFD or computer.


## Generic radar data

Please create pictures, screenshots, text files, or whatever that give as much information about the radar as possible. At the very least
we need to know the _model_, _serial number_ (hopefully the MFD shows this somewhere!) and any other information you can find.

## PCAP

Download and install either `tcpdump` or `Wireshark` (GUI) and learn how to make recordings with it.

## log_to_network

Download the binary for `log_to_network` (see https://github.com/keesverruijt/log_to_network/releases) or compile it from source; see https://github.com/keesverruijt/log_to_network

Check it out by running your PCAP capture program together with `log_to_network` (you may have to whitelist the program when on MacOS, or allow it in your antivirus program on Microsoft Windows). Check that you see the data entered in `log_to_network` in the PCAP file; it sends UDP traffic to IPv4 address 255.255.255.255 port 9999.

## Determine how to limit PCAP capture size

Using the PCAP program, determine what IP addresses and devices you need to log so that the PCAP file is as small as possible. You may want to limit the source devices, for instance by the radar and MFD Ethernet addresses, or empty out the network (make it as small as possible). To give you an idea, we've had PCAP files sent to us that included data from washing machines!

Do make sure that you're not limiting the data too much: most radars send TO and FROM multicast addresses or broadcast addresses, generally on IPv4 only.

Also make sure that the PCAP file includes the `log_to_network` texts that you enter!

## Create your first PCAP + screen recording

For a first test, start the PCAP recording with the radar in standby. Enter 'tx {range} {gain} <return>' (fill in the actual range and gain) in `log_to_network` (if you are using a camera, make sure this is filmed!) then press 'Transmit' on the MFD (also filming this) then press 'Standby' once you have about 20 rotations of radar data on screen, and as soon as possible type 'standby <return>' in `log_to_network`.

Do this with three different settings:
  1. A useful range (for instance the harbour or bay is clearly visible) and useful gain (for optimal picture).
  2. Minimal range (shortest the radar will do) and zero gain (picture should be empty).
  3. Maximum range (longest the radar will do) and useful gain (for optimal picture).

Upload the MP4 and the PCAP files to a cloud service and send a link to the files to me.

This first test is to set up basics in the Mayara source code like what sort of IP address does the radar send data to and what are the transmit and standby commands sent by the MFD. It will also be used to decode the data spokes coming from the radar.

## Full set

Once you get a go ahead from me that the recording is useful, you need to make more recordings, changing all radar parameters/settings, one at a time.

For this phase the PCAP files will do as long as the PCAP contains the `log_to_network` output; video recordings are not needed.

The PCAPs can be split off (and should be split) to a reasonable size each; preferably less than 50 Megabyte each.

For each setting (gain, sea, rain, etc.) do the following:

- Set the radar to a normal picture so you see a standard picture.
- Start the PCAP.
- Enter `{setting} {value}` followed by enter in `log_to_network`, for example: `sea 0`.
- Set the sea control to 0 in the MFD. 
- Wait 1 second.
- Enter `{setting} {value}` followed by enter in `log_to_network` for the next value, for example `sea 1`.
- Set the control to the next value (for example, sea control to 1) in the MFD.
- If this is a numeric setting with a large range, you can skip some values, e.g. if 'sea' has value 0..100 make sure you have 0, 1, 50, 99 and 100 in the file.
- Stop the PCAP.

Rename the PCAP so that it contains the name of the control that you are varying, then repeat for the next control.
