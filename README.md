# mpr-connect

Connect a retail cartridge of Pokémon Diamond, Pearl, or Platinum to My Pokémon Ranch. Importantly, this bypasses the RSA signature check on the downloaded ROM file, allowing for modded clients to be run.

This requires the Pokémon cartridge to be in Slot-1 of the console while the program is running. To do this, either:
- Use a CFW 3DS/2DS to launch MPR Connect via the Home Menu
- Use TWiLight Menu++ on a modded DSi or CFW 3DS/2DS to launch MPR Connect
- Use a Slot-1 flashcart (R4 etc.) running TWiLight Menu++ or pico-loader to launch MPR Connect, eject the flashcart, and then insert the Pokémon cartridge (DS Lite/Phat only, unless your flashcart is a DSpico)
- Use the HaxxStation exploit to run MPR Connect via DS Download Play

## Building

This is a BlocksDS homebrew ROM. Install [BlocksDS](https://blocksds.skylyrac.net/docs/setup/), then it can be built by running `make` through Wonderful Toolchain.
