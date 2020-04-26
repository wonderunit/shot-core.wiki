# Slater Mini Software

Slater Mini is a small remote control and status display device for Shot Core. It's mounted to a camera used by a director to control the flow of a Shot Core organized production.

The device has single mode states that it is in. It receives events. And it sends out requests.

# States

### Start up

    If record hold down

No Configuration 

Cant connect to wifi

Connecting

Load Shot

Idle

Recording

Star mode

Warning

Waiting - waiting for record or next shot

# Incoming events

start recording

stop recording

shot change

warnings:
    cant record
    low battery
    no audio recording levels



# Button Presses

1 - Record Button

If idle, send a record request
go into waiting mode

If recording, send a stop request
Go into waiting mode

2 - Star

Starmode if idle: set one star
update screen
set timer for 2 seconds
if star pressed again, add one star reset timer
if star > 5 set one star
update screen
if timer run out, set star rating, go to idle screen


3 - Next

CLICK: If idle, send a next shot request
go into waiting

DOUBLECLICK: If idle, send a previous shot request
go into waiting

LONG PRESS: If idle, send a impromptu shot request
go into waiting


one button library
