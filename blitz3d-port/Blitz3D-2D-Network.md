# Blitz3D 2D commands: Network

The original Blitz3D command reference for this group, with the status in this port. Types: `%` integer, `#` float, `$` string.

## CountHostIPs

`CountHostIPs( host_name$ )`  


**Parameters**

- host_name$ - name of host

None.

## HostIP

`HostIP( host_index )`  


**Parameters**

- host_index - index number of host

Returns an integer IP address for the specified host. host_index must be in the range 1...CountHostIPs().

```blitzbasic
; First call CountHostIPs (blank infers the local machine)


n = CountHostIPs("")


; n now contains the total number of known host machines.





; Obtain the internal id for the IP address


ip = HostIP(1)





; Convert it to human readable IP address


ipaddress$ = DottedIP$(ip)





Print "Dotted IP Test"


Print "=============="


Print ""


Print "Internal Host IP ID:" + ip


Print "Dotted IP Address:" + ipaddress$


Print ""


Print "Press any key to continue"





WaitKey()





End
```

## DottedIP

`DottedIP$( IP )`  


**Parameters**

- IP - integer IP address

None.

```blitzbasic
; First call CountHostIPs (blank infers the local machine)


n = CountHostIPs("")


; n now contains the total number of known host machines.





; Obtain the internal id for the IP address


ip = HostIP(1)





; Convert it to human readable IP address


ipaddress$ = DottedIP$(ip)





Print "Dotted IP Test"


Print "=============="


Print ""


Print "Internal Host IP ID:" + ip


Print "Dotted IP Address:" + ipaddress$


Print ""


Print "Press any key to continue"





WaitKey()





End
```

## CopyStream

`CopyStream src_stream,dest_stream[,buffer_size]`  


**Parameters**

- src_stream - source stream
- dest_stream - destination stream
- buffer_size (optional) - buffer size of stream

Copies a stream.
