## MRTP Wiki - Signs

If you got the `mrtp.util.create`-Permission you can create Signs for the RandomTP. These signs are very practically, just click on it and you will teleported, when you got the `mrtp.teleport.sign`-Permission.

The basic Syntax of the sign is easy. Just write [RandomTP] in the first line of a sign:
```
[RandomTP]



```
The [RandomTP] will appear blue and you are going to recieve a message if the sign was created successfully.

To teleport a player in a specific world to a randomn location you can write additionally the name of the world.
```
[RandomTP]
Freebuild


```
By clicking the sign, the plugin will look in the config for a world that matches. If there is no such world, the plugin will teleport in the current world.

Other possibilities for writing on the signs are:
RandomTP in the current world, three lines comments on the sign:
```
[RandomTP]
Hey this is an
example message 
for this cool sign
```

RandomTP in a specific world with two lines of comments:
```
[RandomTP]
Freebuild
This is a short
but cool message
```