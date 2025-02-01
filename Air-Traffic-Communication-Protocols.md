Confused? That's normal! This is all pretty confusing, and the existing resources on the web are pretty bad. Here's [a video](https://www.youtube.com/watch?v=1kE1Kg0JEYs) that explains most of it pretty clearly.

## Legacy system

Historically, air traffic has been monitored by ground radar. Airports and other stations have a main radar that can detect nearby aircraft. It's limited, though. It doesn't update that often - usually sweeps are in the neighborhood of 6 seconds apart. And most non-military radar can't tell what your altitude is. It also can't tell who you are - your callsign or other identifier. It just knows *something* is there. This basic, reflection-based radar is called the **primary radar**.

### SSR

To address these limitations, people created **SSR** (Secondary Surveillance Radar) and transponders. An airport can send out an "interrogation" signal on 1030 Mhz. When a transponder receives an interrogation signal, it replies on 1090 Mhz with a few bits of information. The information includes, at the very least, the plane's identity, via a code called its **squawk**. If the transponder is using **Mode A**, that's all it includes. **Mode C** also gives the plane's identity, but adds its altitude. **Mode S** is a newer mode that adds even more information. S is the only one that shows up on ADS-B Exchange (via [MLAT](https://en.wikipedia.org/wiki/Multilateration)).

The military uses a different set of modes, numbered 1 through 5. Mode 3 corresponds to Mode A and C. The military also uses Mode S though. Mode 5 apparently is an encrypted version of Mode S and ADS-B. Supposedly the FAA can decrypt it. Maybe this is a reason military aircraft don't show up?

[This Wikipedia article](https://en.wikipedia.org/wiki/Aviation_transponder_interrogation_modes) has a good overview. And [this video](https://www.youtube.com/watch?v=fU05voAepNs) covers most of this.

#### ICAO address

One thing Mode S adds is an **ICAO** address. This is a 24-bit code that's meant to permanently identify an aircraft. They're usually displayed in hexadecimal, like "A026E1". This code is displayed as the 2nd line in the details pane for aircraft on the [ADS-B Exchange map](https://globe.adsbexchange.com/). It's also how aircraft are identified in "Share" links like [https://globe.adsbexchange.com/?icao=ae1165](https://globe.adsbexchange.com/?icao=ae1165).

#### Limitations

SSR can have issues. If two planes are close to each other, their transponder replies can get mixed up, resulting in **Garbling**. If a transponder is replying to one ground station while another ground station is listening, the resulting confusion is called **Fruiting**. Also, radio reflections from the ground or mountains can cause **Ghost Targets**. Lastly, there are only 4096 possible squawk codes, a lot fewer than there are aircraft! So these codes can't be permanent identities. Instead, they're temporary, chosen by the Air Traffic Control (**ATC**) in charge of the airspace you're currently flying through.

## ADS-B

**ADS-B**, or Automatic dependent surveillance - broadcast, is the most straightforward protocol. **ADS-B Out** is the broadcasting function of ADS-B. Planes equipped with ADS-B Out get their position from GPS and broadcast it automatically, once a second. Planes with **ADS-B In** can then receive these signals and know where nearby planes are, without the involvement of ATC on the ground. **ADS-B Exchange** can also listen to these signals! It's the main way we get plane location data.

The transmissions include more information than just location, too. It also includes the plane's velocity, callsign, model, and other stuff.

There's also satellites involved! They listen to ADS-B broadcasts from planes and transmit it to special ground receivers. This is mainly intended to cover remote areas like oceans. The transmissions from the satellites are through a different protocol, but some people like [thebaldgeek](http://thebaldgeek.net/) have set up special dishes that can receive the data and feed it to ADS-B Exchange. See the raw data [here](http://thebaldgeek.net:2880/ui/)!

### Adoption

In the US, all planes were required to equip ADS-B Out by Jan 1, 2020. But it seems they have not all done so!

Also, apparently ADS-B In is even rarer. Most airliners don't have it.

## ADS-R

There are two frequencies the ADS-B transmitters use. 1090 Mhz ("1090ES") is most common on high-flying aircraft (above 18,000 feet in the US), and 978 Mhz ("UAT") is mainly used on lower-altitude [general aviation](https://en.wikipedia.org/wiki/General_aviation) planes. They don't talk to each other!

This is why ground stations are involved in the system. Transmitters across the country listen to both ADS-B frequencies and rebroadcast on the data on both frequencies. This is called **ADS-R**, with an R for "Rebroadcast". That's how 1090 Mhz planes find out about 978 Mhz planes, and vice versa.

### Restrictions

Also, towers only broadcast ADS-R and TIS-B data relevant to specific planes nearby that have ADS-B In. The data only includes aircraft within 15 nautical miles and 5,000 vertical feet (3,500 for TIS-B) of the ADS-B In plane. And the towers find out about nearby ADS-B In planes when the planes announce themselves on ADS-B Out. So passive ADS-B In listeners (like ADS-B Exchange) only find out about the ADS-R and TIS-B aircraft near certain planes. And since there aren't that many planes with both ADS-B In and Out, coverage is spotty at best. [This page](https://ipadpilotnews.com/2019/09/ads-b-traffic-when-does-it-work-when-does-it-not/) gives the details.

## TIS-B

There are still planes out there without ADS-B equipped or enabled. Planes can't see them just by listening on their ADS-B In. But existing radars on the ground can. So ground stations help out by broadcasting that info to planes. This is called **TIS-B**, or Traffic information service - broadcast. To be included in TIS-B data, aircraft must include altitude info in their transponder signals. That is, they must have at least Mode C enabled.

Note: see the section about ADS-R restrictions above for limitations that apply to TIS-B too.

## FIS-B

The ADS-B system is also used to provide weather information to planes. This is only transmitted on the 978 Mhz frequency for some reason, and it's referred to as **FIS-B**, or Flight information services - broadcast.

## TAS/TCAS

For safety, planes can be equipped with a Traffic Collision Avoidance System (**TCAS**) and/or Traffic Advisory System (**TAS**). These are short-range systems meant to warn pilots of nearby aircraft they're in danger of hitting. These work like like SSR, broadcasting on 1030 Mhz and receiving transponder replies on 1090 Mhz.

TCAS doesn't need an ADS-B transponder that broadcasts its location. It only needs one that broadcasts its altitude (e.g. as old as Mode C). It figures out whether the other aircraft is on a collision course [by using time of flight](https://aviation.stackexchange.com/questions/1883/how-does-tcas-work) to determine the distance to the other aircraft, plus a directional antennae to determine its direction. Technically it may not even need the direction, because the basic algorithm simply looks at the altitude, distance, and closing speed (which it can get by two distance measurements) to determine if there's a risk of collision.

If there's a risk of collision, it will issue a warning. Modern versions of TCAS will also issue a resolution advisory (RA), as long as the aircraft is more than 1000 feet above ground level. Below 1000 feet, there's a risk that it could send you into the ground. It will tell one aircraft to ascend and the other to descend, coordinating between the two TCAS systems to make sure they don't choose the same direction.

## ADS-A/ADS-C

The C in **ADS-C** stands for "Contract". It's also known as **ADS-A** ("Addressed"). It's a two-way communication protocol for ground controllers to request certain things from aircraft. One thing it does is it lets controllers communicate with aircraft in the middle of the ocean or remote areas via satellites. It tells planes how often to report their location, usually on the order of every 10 minutes, but in the future it will be 3.2 minutes.

**ADS-C** is communicated over the Aircraft Communications Addressing and Reporting System (**ACARS**) protocol.

There's some info about it on [this page](https://www.inmarsat.com/blog/whats-the-big-deal-about-the-faas-commitment-to-use-ads-c/) (the section "What exactly is the difference between space-based ADS-B and ADS-C?").

## ADS-B Exchange

So where does the data for ADS-B Exchange's map come from? The site is powered by a network of crowdsourced **feeders**. Basically, volunteers set up radio receivers in their homes. They act like ADS-B In receivers, listening to ADS-B signals on 978 Mhz and 1090 Mhz. They can hear planes, as well as ADS-R and TIS-B from ground stations. And some people set up special receivers that can receive ADS-B and ADS-C info from satellites.
