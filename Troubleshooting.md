## MRTP Wiki - Troubleshooting

##### The plugin returns a red error while running a command
The plugin noticed an error while testing you config. These errors are listed in the log. Common errors are: You may forget to set `configured` to true or you have a world in the enabled_worlds list which isn't configured later.

##### Something (Price, Falldown ...) I have configured does not work
Pay attention on exact spelling. Use only Integer values (like 10 or 99) for falldown etc. or double values (like 2.99, Use a point (.)!) to set up the price.

##### When I teleport a strage message appears: Can't find save location
This error appears in if the `minimal_dist` is greater than the normal border-size or if the most parts of the worlds are disabled materials. 
If you use the WorldBorder-plugin mode you may have removed the worldborder.

##### My Server is lagging!
This happens if a player teleports in chunks that are not genereated. Set the area in which you can teleport much smaller.