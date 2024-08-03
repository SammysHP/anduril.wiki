# Looking for modifications of Anduril?

This is an overview over most of my modifications to Anduril. *Some branches may contain more than one commit*, so make sure to merge the full branch or get patches for all commits.


## Maintained patches

- **[lockout-manual-memory](https://github.com/SammysHP/anduril/tree/lockout-manual-memory)**<br>
  Reset to manual memory when entering lockout. This ensures that the light has a consistent state when entering lockout.

- **[more-aux-patterns](https://github.com/SammysHP/anduril/tree/more-aux-patterns)**<br>
  Add more aux LED patterns like short low intensity blinks, short high intensity blinks or no aux LEDs at all (but keep the switch LED enabled). Works for classic and RGB aux LEDs. Also fixes some edge cases of aux handling.

- **[ramp-border-delay](https://github.com/SammysHP/anduril/tree/ramp-border-delay)**<br>
  You have noticed the blip when ramping up and down on some lights, right? It marks the switchover from one to the other channel. But it's almost impossible to stop right at the threshold. Well, this patch adds a little pause at the switchover so that you can stay at the maximum level of that channel. Pull request [ToyKeeper/anduril!17](https://github.com/ToyKeeper/anduril/pull/17).


## Obsolete

- **[momentary-turbo](https://github.com/SammysHP/anduril/tree/momentary-turbo)**<br>
  Allow to use turbo in momentary mode (5C). Now included in Anduril 2.
- **[more-smooth-steps](https://github.com/SammysHP/anduril/tree/more-smooth-steps)**<br>
  Smooth on/off at more places that were missed during the initial implementation. Now partially merged into upstream. For the second part see [ToyKeeper/anduril!21](https://github.com/ToyKeeper/anduril/pull/21).


## More

There are [additional patches](https://github.com/SammysHP/flashlight-firmware/wiki/Modifications-Overview) hosted in my old mirror, some of which aren't ported yet and some which are abandoned.