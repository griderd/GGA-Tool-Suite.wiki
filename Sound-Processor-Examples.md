# Biplane Engine
For a biplane engine noise, you need:
1. White Noise
   * amplitude = 1
1. Sine Wave
   * amplitude = 1
   * frequency = 15
1. Overlay Mixer
   * a = White Noise
   * b = Sine Wave

The output of the Overlay Mixer can be sent to the Process node.

The White Noise provides the noise of the engine and wind, and the Sine Wave provides the sputter rate. When combined via the Overlay Mixer, we get a sputtering white noise sound. The original range of this value is between 2 and -2, which then gets cut off at -1 to 1 in the Process node. This is fine in this case, and helps provide some of the abruptness to the sound.

Adjusting the frequency of the Sine Wave changes the sputter rate.