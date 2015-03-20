This is a simple framework designed for remaking _Thrust_, the best game that was ever created.

Some selling points:

  * Low system requirements (the audio engine uses about 20 % CPU time on a 366 MHz Dingoo, at 22 Khz)
  * Pixel-accurate sprite-sprite and sprite-background collision checking
  * Sound synthesis for music and effects
  * C99 (GNU99)
  * SDL
  * GUI stuff for simple mouse control

In short: the feature set is something that could be found inside an generic video game console circa 1991. The API is relatively simple, yet uses some (stupid) tricks. The main goal is to provide pixel-accurate collisions which is a very important feature for a [thrustlike](http://kometbomb.net/2008/06/18/thrustlikes/) game. The synth and the music routine are thrown in just for fun.
