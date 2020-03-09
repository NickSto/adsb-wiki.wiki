random mlat rant:

so first you need to synchronize the oscillators of two SDR receivers.
because the system clock isn't nearly precise enough.
so you just count the samples you get from the SDR, that turns into a timestamp that just starts at 0 when you start dump1090
mlat-client gets that timestamp with every message it gets from dump1090
certain messages are sent to the server for synchronization.
for sync ADS-B location message pairs are used.
for an ADS-B location message you don't know when it happened, but it is sent at a certain point in time.
using its location you can calculate travel time to the receiver who received that message.
now if two receivers get the same message pair and that information makes it to the server, the server can build a conversion how to translate the oscillator timestamps of the one receiver into the clock of the other one ....
then you have a synchronization.
now you need at least 4 synced receivers .... and then you can calculate a position from the arrival time at the 4 receivers for any message you choose.
suffice it to say ... it's somewhat complicated.
---
other guy Last Thursday at 4:53 PM
heh. It will take a little more time before I understand everything there. Is it way off to say that it uses signal time difference between synced receivers to geolocate aircraft?
---
wiedehopf Last Thursday at 4:54 PM
no.
and it syncs using ADS-B location messages :slight_smile:
---
other guy Last Thursday at 4:54 PM
ah
---
wiedehopf Last Thursday at 4:55 PM
basically ... you know the plane location and the distance to the receiver.
so you know the exact travel time for the message.
you never sync with real time ... all clocks are just offsets towards each other.
---
other guy Last Thursday at 4:56 PM
So on my adsbx sync stats, it says 75 peers. Does that mean I'm synced with 75 other feeders?
---
wiedehopf Last Thursday at 4:56 PM
yes.
---
other guy Last Thursday at 4:56 PM
Got it
---
wiedehopf Last Thursday at 4:57 PM
the sync count for each peer tells you how many commone ADS-B location message pairs you've seen.
how much overlap there is between you so to say (in regards to ADS-B planes)
how well you receive those ADS-B planes is also relevant obviously.
if you only receive every 10th message from an ADS-B plane, syncing based on it will be unlikely.
