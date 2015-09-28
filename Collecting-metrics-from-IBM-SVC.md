The IBM SVC has the possibility to collect metrics data. The data is gathered on each of the SVC nodes and can then be copied over to the configuration node and copied via scp to a server for further analysis.

The data format is described in these posts:
* [Overview of SVC V5.1.0 Performance Statistics](http://www-01.ibm.com/support/docview.wss?uid=ssg1S1003597)
* [Field Descriptions for SVC / Storwize Performance Data File QSVCPORTS](http://www-01.ibm.com/support/docview.wss?uid=nas8N1020228)

The classical tool to analyze SVC performance is stor2rrd (sourcecode at GitHub) which is based on RRDTool.

svc-graphite

Customization for svc-graphite:

Enable UDP (some feeds like svc-graphite only support UDP): /etc/opt/csw/graphite/carbon.conf

ENABLE_UDP_LISTENER = True

Raise size of carbon cache files created during initial setup: /etc/opt/csw/graphite/carbon.conf
MAX_CREATES_PER_MINUTE = inf
Raise udp incoming buffer size, especially
ndd -set /dev/udp udp_max_buf 4194304 (doubled)
ndd -set /dev/udp udp_recv_hiwat 4194304 (same)
Zurzeit stehen die auf 16777216

Solaris Tunables
Verify no increase in udpInOverflows from netstat -s

SVC Command-Line Interface User's Guide (PDF)


1. cpdumps auf Controlnode
2. scp -r in neues Verzeichnis
3. Welche von den Dateien sind in dem Archivverzeichnis? neue -> svc-graphite
4. Sachen älter als 1 Woche aus Archiv löschen

https://github.com/dago/stor2rrd/blob/master/dist_storage/bin/svcperf.pl

http://demo.stor2rrd.com/?menu=2197d52&tab=0

NodeNodePrint:


Read IO Rate (IO/s): perSecond(ro)
Write IO Rate (IO/s): perSecond(wo)
Total IO Rate (IO/s): perSecond(sum(ro+wo))

Read Data Rate (KB/s): perSecond(rb*512)
Write Data Rate: perSecond(wb*512)
Total Data Rate: perSecond((rb+wb)*512)

Read Transfer Size (kB): divideSeries(perSecond(rb),perSecond(ro)) -> 0 wenn ro=0
Write Transfer Size (kB): wb/wo
Overall Transfer Size (kB): ((rb+wb)/2)/wo

Receive latency excluding inbound queue time (ms): re/ro
Send latency excluding outbound queue time (ms): we/wo
Overall latency excluding queue time (ms): ((re/ro)+(we/wo))/2

Receive latency including inbound queue time (ms): rq/ro
Send latency including outbound queue time (ms): wq/wo
Overall latency including queue time (ms): ((rq/ro)+(wq/wo))/2

Node
Remote Cluster
Remote Node


holtWinters auf freie Pool Capacity