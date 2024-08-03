# Looking for modifications of Anduril?

This is an overview over most of my modifications to Anduril. *Some branches may contain more than one commit*, so make sure to merge the full branch or get patches for all commits.


## Maintained patches

- **[momentary-turbo](https://github.com/SammysHP/anduril/tree/momentary-turbo)**<br>
  Allow to use turbo in momentary mode (5C).
- **[more-smooth-steps](https://github.com/SammysHP/anduril/tree/more-smooth-steps)**<br>
  Smooth on/off at more places that were missed during the initial implementation.
- **[ramp-border-delay](https://github.com/SammysHP/anduril/tree/ramp-border-delay)**<br>
  You have noticed the blip when ramping up and down on some lights, right? It marks the switchover from one to the other channel. But it's almost impossible to stop right at the threshold. Well, this patch adds a little pause at the switchover so that you can stay at the maximum level of that channel.


## More

There are [additional patches](https://github.com/SammysHP/flashlight-firmware/wiki/Modifications-Overview) hosted in my old mirror, some of which aren't ported yet and some which are abandoned.