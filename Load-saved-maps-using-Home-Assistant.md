# **This feature isn't implemented in valetudo yet and is EXPERIMENTAL!**

# Load saved maps using Home Assistant
With the help of this manual it is possible to load previously manually saved maps using a shell_command in home assistant to run a script on the Roborock S5.

## Requirements
* ssh keypair WITHOUT a password!
* Home Assistant 
* SSH-Access to the Roborock
* SSH-Access to Home Assistant

## Save Maps the maps Roborock
Best Practice is to start a full cleaning with all doors open, so you always could revert to a map without closed doors!
When the robot is back at the dock connect to it using SSH.

Save the following files to `mnt/data/valetudo/maps/floor1/, floor2/,... `:

`mnt/data/rockrobo/last_map` saved map

`mnt/data/rockrobo/PersistData `virtual zones and walls?

`mnt/data/rockrobo/ChargerPos.data` named positions

