
== Starting ==
The meta will begin by navigating to the Ursuins area. You do not need to already be at the Ursuins area to start the meta. You can start the meta from anywhere, but make sure your character is not in the actively fighting or your character is otherwise "busy" when you start the meta, as to avoid interfering with the navigation.

If your character knows the Rossu Morta Chapterhouse recall spell, it will use that spell to get to the chapterhouse. Otherwise, it will  use /haven and use the statue to teleport. 

== Flagging ==
The meta will start by talking to Gribble to flag. If your timer is not yet up to flag, you can still run the meta, and it will periodically check if your timer is up. When the timer is up, it will navigate to Gribble to flag, and resume hunting. This means that you could start the meta with 2 hours left before you can flag, leave for several hours, and come back with the kill task complete. 

== Hunting ==
After flagging, your character will navigate to the hunting area and being killing Ursuins. Your character will hunt along whatever navigation route is defined in the UrsuinsHunting.nav file. You can modify the included UrsuinsHunting.nav file to suit your own desired hunting route, but the hunting route should not start too close to the house as to avoid getting monsters stuck inside, or potentially attacking players that aren't buffed yet.

If you want to build your own hunting route from scratch, ensure it is named UrsuinsHunting. Since some of the Ursuins are down the hill from the house, you may want to experiment with different routes to ensure your character can navigate smoothly without getting stuck anywhere. 

== Turning In Kill Task ==
When you've killed the requisite number of Ursuins, the meta will navigate your character back to Gribble to turn in. NOTE: there is no checks in place to ensure you don't waste luminance. It's strongly advised to spend down your luminance if you are close to your cap to avoid any luminance being wasted. 

After turning in, the meta will resume killing Ursuins. A future version will include the option to set another meta of your choosing to start once the Ursuins KTs are complete.

== Death ==
When your character dies, it will navigate back to the area and resume. The eye in the Rossu Morta chapterhouse that teleports you to the area clears your vitae, so the meta doesn't bother to talk to Carmen, since the eye will do it, anyway.

== Safeguards ==
To ensure the meta runs as smoothly as possible, it will check if your character is in certain states for too long, and if so, it will reset. 
