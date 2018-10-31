## Fields

* **DateTimeRecorded** - _unix time_ - Unix time at which data was retrieved from source

* **Rcvr** - _integer_ - Receiver ID number.  it is a unique ID referring to which specific receiver logged the data. Receiver number is 5 to 7 digit integer, with the format of “RRRYXXX” Brief explanation below:

  * RRR – Receiving server.  Could be from 1 – 3 digits.

    * Servers 1-7 are servers that receive load-balanced incoming connections, either in VRS or Beast/RAW format. 
Incoming feeds are dynamically assigned to one of these servers, and the receiver ID “XXX” is also dynamically assigned. 

    * Server 100 is the “Custom Feed” server, where feeders can send to a specific port and always get the same feeder ID.

  * Y – Type of feed.

    * 1 = Beast/RAW

    * 3 = Compressed VRS

    * 5 = Satellite/Inmarsat/JAERO

    * 6 = Aggregated from a group of receivers

  * XXX – a unique number assigned to feeds.  Static on server 100.  Dynamic on other servers.

* **ICAO** - _6 digit hex_ - six-digit hex ID broadcast by the aircraft.

* **Reg** - _alphanumeric string_ - registration looked up from table by ADS-B exchange.

* **Fseen** - __datetime_ - epoch format__ - date and time the receiver first started seeing the aircraft on this flight.  Accurate for a single receiver, but as the plane is detected by different receivers, this will change. __Not sure if this actually has any use and needs to be recorded in the database?__

* **Tsecs** -  _integer_ – The number of seconds that the aircraft has been tracked for.  Will change as aircraft roams between receiving servers. __Not sure if this actually has any use and needs to be recorded in the database?__

* **Cmsgs** - _integer_ – The count of messages received for the aircraft.  Will change as aircraft roams between receiving servers. __Not sure if this actually has any use and needs to be recorded in the database?__

* **Galt** - _integer_ – The altitude adjusted for local air pressure, should be roughly the height above mean sea level.

* **InHG** - _float_ – The air pressure in inches of mercury that was used to calculate the AMSL altitude from the standard pressure altitude.  __Not sure if this actually has any use and needs to be recorded in the database?__

* **Lat** - _float_ – The aircraft’s latitude over the ground.

* **Long** - _float_ – The aircraft’s longitude over the ground.

* **PosTime** - _epoch milliseconds_ – The time (at UTC in JavaScript ticks, UNIX epoch format in milliseconds) that the position was last reported by the aircraft. This field is the time at which the aircraft was at the lat/long/altitude reported above.

* **Spd** - _knots, float_ – The ground speed in knots.

* **Trak** _degrees, float_ – Aircraft’s track angle across the ground clockwise from 0° north.

* **TrkH** _boolean_ – True if Trak is the aircraft’s heading, false if it’s the ground track. Default to ground track until told otherwise.

* **Type** - _alphanumeric string__ – The aircraft model’s ICAO type code. This is looked up via a database based on the ICAO code.  This information is only as good as the database, and is not pulled off the airwaves. It is not broadcast by the aircraft.

OpIcao (string) – The ICAO code of the operator.  Non-exhaustive list here: https://en.wikipedia.org/wiki/List_of_airline_codes
Sqk (4-digit integer) – Transponder code.  This is a 4-digit code (each digit is from 0-7) entered by the pilot, and typically assigned by air traffic control.  A sqwak code of 1200 typically means the aircraft is operation under VFR and not receiving radar services. 7500 = Hijack code, 7600 = Lost Communications, radio problem, 7700 = Emergency.  More info on codes here: https://en.wikipedia.org/wiki/Transponder_(aeronautics)
Vsi (integer) – Vertical speed in feet per minute. Broadcast by the aircraft.
VsiT (boolean) – 0 = vertical speed is barometric, 1 = vertical speed is geometric. Default to barometric until told otherwise.
WTC (integer) – Wake Turbulence category.  Broadcast by the aircraft.
0 = None
1 = Light
2 = Medium
3 = Heavy

EngType (integer) – Type of engine the aircraft uses. This is looked up via a database based on the ICAO code.  This information is only as good as the database, and is not pulled off the airwaves. It is not broadcast by the aircraft.
0 = None
1 = Piston
2 = Turboprop
3 = Jet
4 = Electric

rom (string) – The code and name of the departure airport. Based on user-reported routes, and is quite often wrong.  Don’t depend on it.
To (string) – The code and name of the destination airport. Based on user-reported routes, and is quite often wrong.  Don’t depend on it.
Gnd (boolean) – True if the aircraft is on the ground. Broadcast by transponder.
Call (alphanumeric) – The callsign of the aircraft.  Typically, this can be set by the pilot by entering it into the transponder prior to flight.  Some aircraft simply leave it as their registration number.  Occasionally, you might see “interesting” things (like jokes) entered in this field by the flight crew.
CallSus (boolean) – True if the callsign may not be correct. Based on a checksum of the data received over the air.

