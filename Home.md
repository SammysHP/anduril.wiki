# flashlight-firmware git mirror

## What is this repository?

It is a mirror of ToyKeeper's [Anduril flashlight firmware repository](https://github.com/ToyKeeper/anduril). As mirroring is done by hand it might not always be up-to-date. Refer to the [upstream repository](https://github.com/ToyKeeper/anduril) for the latest official versions.

## History

Previously upstream was [hosted at launchpad](https://launchpad.net/flashlight-firmware) and used the bizarre ~Bazaar~ Breezy for version control. For easier collaboration I created a git mirror hosted on GitHub. Due to nondeterministic mapping between Breezy and Git objects, stable hashes were not guaranteed. You had to be careful when relying on these commits or if you wanted to mix it with your own Breezy branches.

## Is there more?

Yes, I also maintain a collection of patches that I'm using on my flashlights. They are mostly modifications to Anduril to add features or fix bugs that annoy me. The goal is to get them merged upstream eventually, but this progresses slowly and might take some time.

You can find a summary of all my maintained patches at the [[Modifications-Overview]] page. There are [additional patches](https://github.com/SammysHP/flashlight-firmware/wiki/Modifications-Overview) hosted in my old mirror, some of which aren't ported yet and some which are abandoned.