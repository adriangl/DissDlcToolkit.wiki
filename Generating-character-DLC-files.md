The user interface for generating character DLC files is very simple:

![Xwp3FVe](https://github.com/adriangl/DissDlcToolkit/assets/1565021/b60fe3f8-3bd7-416a-9855-4ae3bac0edff)

Here you can edit a few fields:

* Character: As the name implies, the character that you want to generate the DLC files for.
  * NOTE: Aerith DLCs don't work, there must be some issue in-game for that, you must override an existing slot for them to work.
* DLC Costume slot: The game provides 9 DLC slots for each character to use. Select the one that fits your needs. You can also select Normal, Alt.1 & Alt.2 & Manikin costumes for those characters that allow it.
* Include manikin effects: if you leave this checked, then your DLC will include data from the manikin version of the character, including voices & EX effects.
* Player/Assist DLC slot: The game allows a total of 255 DLC slots (this is, 255 player and assist DLCs); select which ones your DLCs will use
Player/Assist GMO/GIM: Just find your GMO/GIM in your filesystem, nothing fancy here :P
  * NOTE: The Player GIM File 2 will only be enabled if you select Cecil as the character you want to create your DLC for.

When everything is ready, just click `Generate!`. This will generate the DLC files in the "dlc" folder next to the program executable.