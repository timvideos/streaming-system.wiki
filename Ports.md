

## Collector

The collector needs Internet access to the encoder.

### Outgoing
 * 15000 - Video data from collector to encoder

### Incoming
 * 22 - SSH
 * 7531 - Flumotion Admin interface

## Encoder

### Incoming
 * 22 - SSH
 * 7531 - Flumotion Admin interface
 * 8080 - HTTP Server for client video streams
 * 8081 - HTTP Server for preview video stream (should only be accessible from preview generation machine).
 * 15000 - Video data from collector to encoder
