Welcome to the **WLED Realtime Smoothing** wiki!

This fork contains an implementation of _Realtime Smoothing_ (RTS) in WLED.   RTS smooths the playback of periodically delivered [Realtime UDP](https://github.com/Aircoookie/WLED/wiki/UDP-Realtime-Control) data.  It works by:

* Allocating a pre-specified number of buffers (default: 5) in a ring to "store up" and "play back" frames at _just the right time_;
* Inferring the average and spread of the time interval between frame arrivals (`deltaT`) using an initial training phase, followed by a long time base sigma-clipped exponential moving average;
* Maintaining a target _bin fullness_ (default: 1/2 #bins + 1) using active feedback control, _guiding_ the `deltaT` interval up or down by an amount proportional to the time-smoothed error.

Tested on ESP32 with 232 LEDs. 

## Realtime Smoothing in action

Click to play:
<div align="left" style="border:3px 50% black;">
      <a href="https://www.youtube.com/watch?v=uZ52QPZrdwA">
         <img src="https://img.youtube.com/vi/uZ52QPZrdwA/0.jpg" style="width:100%">
      </a>
</div>


## Enabling

You must compile WLED to use Realtime Smoothing.  Use an environment like this (e.g. in file `platform_override.ini`) to build from the `rtsmooth` branch:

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

(and whatever else you normally include). Note `--filter=direct` is needed to display the pretty log colors.

## Other compile options, which can be used to customize Realtime Smoothing:

```ini
RTS_MAX_PACKETS_PER_UPDATE=4 # max number of packets per frame (default: 1)
RTS_MAX_SIZE=932 # max packet size in bytes (default: `UDP_IN_MAX` (1472))
RTS_N_FRAME=7 # Size of the ring frame buffer (default: 5)
RTS_MAX_GUIDE=0.15 # Maximum "guide fraction" for deltaT feedback control (default: 0.1)
RTS_SIGMA_CUT=10 # Number of standard deviations above deltaT frames will be excluded from the statistics (default: 8)
RTS_EMA_BINS=1000 # Typical average age of bins in the exponential moving average of deltaT (in units of deltaT) (default: 500)
RTS_TARGET=4 # The target ring frame buffer "fullness" feedback control tries to maintain.  Can be decimal.
```

## Anatomy of an RTS log update 

When `DEBUG_RTS` (and `WLED_DEBUG`) are enabled, updates are given over the microcontroller's serial output every 5s.  This can be used to diagnose the quality of your network and tune RTS performance if necessary.  Please disable when not in use. 

Here's what it looks like (though with nicer colors):
```
>>Realtime Smooth: 2199 total samples |█████████████▌      | (avg: 3.377/5)
        Guide Offset: -1.50%, Bin error 0.374
        Dry 2 (0.091%), Overflowed 6 (0.273%), Outliers: 3 (0.136%)
        Packets – waiting: 27, missed: 0
        deltaT: 20.051±4.398 ms (min_index: 0)
```



* `Total Samples`: total number of frames (which could consist of multiple packets) which have arrived. Note that RTS fully resets when WLED determines that realtime sending has ended. 
* `avg`: The average fullness of the bin since the last log update (represented by the bar) .
* `Guide Offset`: the current percentage change being applied by the feedback control to the measured `deltaT` interval. You want this to be relatively near 0%.
* `Bin error`: Very recent average difference between the target and actual buffer fullness.
* `Dry`: The number of times the frame buffer "ran dry". 
* `Overflowed`: The number of times the frame buffer "overflowed". 
* `Outliers`: The number of frames that were too late and so excluded from the `deltaT` statistics. 
* `Packets waiting`: How many packets were waiting during each notifications check (mostly internal detail).
* `Packets missed`: How many packets were missed by the polling.  Only non-zero for multi-packet updates (`RTS_MAX_PACKETS_PER_UPDATE` > 1).  Note that this number assumes that your sender sends precisely `RTS_MAX_PACKETS_PER_UPDATE` for each frame (which isn't required). 
* `deltaT`: RTS's current guided estimate of the interval in milliseconds between updates ("frames"), and the standard deviation in that time estimate. 

## Frequent Questions:

1. **Does this really work?** Yes (at least for 1 or few packets per frame, down to ~15ms frame intervals).  See [this video of RTS in action](https://youtu.be/uZ52QPZrdwA). 
1. **Multiple Packets?  Do tell!** The `DNRGB` and new `DNRGBW` WLED UDP protocols are specifically designed to allow multiple packets per update.  This is to get around the 1472 byte UDP packet limit.  They work by specifying a starting index, followed by all the pixel data. RTS tracks these packets by recording the minimum such starting index seen, and calling that the start of a new frame when it arrives. In practice this means senders should send the lowest index frame first. Note that packet loss on-device is currently a strong possibility with multi-packet frames.  A new method to avoid this is being explored. 
1. **Doesn't RTS introduce additional latency?** Yes, approximately `RTS_TARGET * deltaT` worth.  This the price you pay for reducing _jitter_ (i.e. variation) in the playback interval.  You can reduce latency this by decreasing `RTS_N_FRAME`, at the cost of more overflow/dry buffer events. For modest playback speeds (below 30Hz), 3 buffers may suffice. 
1. **Is this suitable for sound reactive animations?** Depends. First, does the realtime system deliver frame updates at a (relatively) fixed rate (like 30Hz, 42Hz, etc.).  Some variation is fine; RTS will consider that extra jitter and respond accordingly.  
1. **OK fine, but what about the added latency?** A concrete examples might help. For say 20ms frame intervals (50 Hz updates) and the default config, RTS only adds 60ms of extra latency (on top of the average latency your network provides; for my crummy Wifi, about 30-40ms).  Note that sound travels about 1ft/ms, so in terms of delay, a sound-light system with 60ms latency is about the same as standing 60' away from a system in perfect sync.  Many playback systems (like Airplay) can negotiate a small fixed additional audio delay per device, so that sync could be tuned.  In practice, jitter is more noticeable by far than <100ms of sync delay, since multiple WiFi packets can arrive 150ms or more "late", often followed by a "pileup" of closely spaced packets. 
1. **Why not just use TCP?** TCP offers guaranteed delivery and packet order at the cost of lots of overhead for packet confirmation, resend requests, etc.  UDP is more suitable for realtime applications where the loss of a few packets isn't so important.
1. **What happens if the RTS buffer _runs dry_?**  In that case, RTS guides `deltaT` to be slightly longer, and waits for packets to come in, gradually re-filling the buffer.  Unless it's a very long dry spell, you won't even notice. 
1. **What happens if the RTS buffer _overflows_?** A frame is immediately removed from the buffer and displayed to make room (likely somewhat before its appointed time).  Feedback control smoothly speeds up playback somewhat to bring down the buffer fullness.  No frames are dropped or lost.
1. **What if packets are swallowed by my network?** This will just look like a high `deltaT` outlier and RTS will smoothly guide the buffer back to target fullness. You likely won't notice. 
1. **How do I tune this?** First option: don't.  Defaults should work quite well.  Otherwise, enable the logs (see above) and check the fraction of time you ran dry or overflowed.  Should be <1% once it stabilizes.  If it's more, try increasing `RTS_N_FRAME`.  If there are lots of overflows compared to dry times, you probably have a "long tail" of late arriving packets: try reducing (slightly) `RTS_SIGMA_CUT` (and visa versa for the opposite situation).  Or try moving `RTS_TARGET` away from the problematic side of the buffer (too empty or too full).  Don't move this much though: for every bunch of late packets, a bunch rapidly arriving ones will show up soon!
1. **Will RTS remove _all_ WiFi related artifacts?** Almost.  Rarely, a group of packets arrives _really late_ and the buffer will have run dry.  In practice these hiccups are rare and if you get them often, you should check your wifi network.
1. **Does RTS average, invent, or throw out data?** No. All data are shown exactly as received, just at a (more) uniform time interval than their scattershot arrival times. 
1. **Does RTS work for ES131, Artnet, TPM2.net, etc.?**  No, for now it is limited to the "plain" UDP protocols supported by WLED.  Note that multi-packet frames are only supported by the DNRGB and DNRGBW protocols.  Adding support for the other sync protocols is under consideration. 