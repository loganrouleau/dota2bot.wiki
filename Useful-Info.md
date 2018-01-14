To make a vector use Vector(x,y,z)

Vector is of datatype "userdata" in lua which is essentially a C datatype. Valve made Vector in the underlying C code and it is exposed to the lua through Vector(x,y,z)

All of the global variables can be looked at by using the "_G" table (that's how I found the Vector function originally)

You can use dota_bot_reload_scripts command in console to reload your bot scripts.
