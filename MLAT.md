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