# **Original Level Whiteboxing**
The level started off with one very basic jump. It is designed to be very easy to clear by just pressing D, but if you don't hit it hard enough you will hit the lip of the landing and bounce into the ground. <br>
![](https://cdn.discordapp.com/attachments/770306903141122115/822423573658337311/unknown.png)

Then we have a large jump. This introduces the boost pad to the player. The jump is of a reasonable difficulty if you don't run into it with enough speed, but it is fine with a bit of acceleration. Getting the size of the jump correct was slightly difficult, as I didn't want it to be too difficult.
<br>
![Second Jump](https://cdn.discordapp.com/attachments/770306903141122115/822424442831241226/unknown.png)

The loop was a bit more difficult to do. It was important to get enough speed to go up the ramp and make it to the top, but oddly enough, due to the way force is applied to the character, the player actually speeds up as they go up. This loop is a set up for the bounce pad, you you have to reach it with the correct speed to make it to the other side. Also, the player is upside down as they get to the gap to the bounce pad, meaning they must re orientate themselves for the landing.
![](https://cdn.discordapp.com/attachments/770306903141122115/822426605065732116/unknown.png)

The next parts are very simple - a large jump that builds up enormous amounts of speed and pans the camera out to see the whole level.
The last part is very technical and forces the player to use the perfect amount of speed to land each jump. Too much and they will fly off the edge and be reset, not enough and they will not make it.