Welcome to the WLED wiki!

This fork contains an implementation of _Realtime Smoothing_ (RTS) in WLED.   RTS works to smooth the playback of periodically delivered [Realtime UDP](https://github.com/Aircoookie/WLED/wiki/UDP-Realtime-Control) packets, by:

* Allocating a pre-specified number of buffers (default: 5) in a ring to "store up" and "play back" frames at just the right time. 
* Inferring the average and spread of the time interval between frame arrivals `deltaT` using an initial training phase, followed by a long time exponential moving average. 
* Tracking the "bin fullness" and attempting to maintain it at some target fullness (default: 1/2 #bins + 1) by using active feedback control, _guiding_ the `deltaT` interval up or down by an amount proportional to the (time-smoothed) error (up to some maximum: default 10%).  

Tested on ESP32 with 232 LEDs. 

## Enabling

Use an environment like this (e.g. in file `platform_override.ini`):

```ini
[platformio]
default_envs = esp32rtsmooth

[env:esp32rtsmooth]
board = esp32dev
platform = espressif32@2.0
build_flags = ${common.build_flags_esp32}
	    -D WLED_USE_REALTIME_SMOOTHING
	    -D RTS_MAX_SIZE=932
#	    -D WLED_DEBUG
#	    -D DEBUG_RTS	    
build_unflags = ${common.build_unflags}
lib_compat_mode = strict
lib_ignore =
  ESPAsyncTCP
  ESPAsyncUDP
monitor_flags =
	      --filter=direct
```

(and whatever else you normally include). Note ``--filter=direct` is needed to display the pretty log colors.

## Other compile options

```ini
    -D RTS_MAX_PACKETS_PER_UPDATE=4 # for multiple packets per frame (default: 1)
    -D RTS_MAX_SIZE=932 # if you know your max packet size, defaults to `UDP_IN_MAX` (1472)
    -D RTS_N_FRAME=7 # Size of the ring frame buffer (default: 5)
    -D RTS_MAX_GUIDE=0.15 # Maximum guide fraction for deltaT feedback control (default: 0.1)
    -D RTS_SIGMA_CUT=10 # Number of standard deviations above deltaT for frames to be excluded from the statistics (default: 8)
    -D RTS_EMA_BINS=1000 # Typical average age of bins in exponential moving average of deltaT (in deltaT units) (default: 500)
```

## Anatomy of an RTS log update 

When `DEBUG_RTS` (and `WLED_DEBUG`) are enabled, updates are given every 5s.  This can be used to diagnose the quality of your network and determine how large of a frame buffer you might benefit from.  



* `Total Samples`: total number of frames (which could consist of multiple packets) which have arrived.
* `avg`: The average fullness of the bin (represented by the bar) 

##Frequent Questions:

1. **Why not just TCP?** TCP offers guaranteed delivery and packet order at the cost of lots of overhead.  UDP is more suitable for realtime applications where the loss of a few packets isn't important.
1. **What happens if the RTS ring buffer _runs dry_?**  In that case, RTS guides the interval time longer, and just waits for packets to come in.
1. **What happens if the RTS ring buffer _overflows_?** A frame is immediately removed from the ring and displayed to make room.  The feedback guiding speeds up playback somewhat to bring down the buffer fullness.  No frames are dropped or lost.
