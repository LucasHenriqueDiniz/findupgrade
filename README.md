# FindUpgrade

A **WoW Forever** addon that finds better gear for your character: what is for sale at the auction house, and what comes from quests, dungeons, vendors and reputation. It compares each piece with what you are wearing and shows, slot by slot, what is worth getting, already within your level and your gold.

**[Download](https://github.com/LucasHenriqueDiniz/findupgrade/archive/refs/heads/main.zip)** · [Tudo em português](docs/LEIAME.md)

- **It reads the whole auction house at once.** The scan takes 1 to 2 minutes, and the game allows one every 15.
- **It knows your role.** Healing, spell damage, strength or agility DPS, hunter and tank each value stats differently. You can change the weight of any stat.
- **It thinks of weapons in pairs.** A two-handed weapon is compared with one hand plus shield, book or a second weapon, using what you already have.
- **It tells you in the tooltip.** Hover any item and see if it is an upgrade, how much, in place of what, and where it comes from.
- **You set the limits:** level, highest price per piece, and only what your gold can pay.

The window is in Portuguese. The stats are read in any language of the game, but a few of them, such as hit and critical chance, only with the game in English.

## Installing it

1. Download the ZIP above and open it.
2. Copy the folder **`FindUpgrade`**, the one with `FindUpgrade.toc` inside, to:
   ```
   World of Warcraft\_forever_\Interface\AddOns\
   ```
3. Close the game and open it again. `/reload` is not enough for a new addon.

## Using it

Open it with the green button on the right edge of the character window, with **Gear upgrade** at the auctioneer, or by typing `/fu`. The first time, at the auctioneer, it scans everything and fills the window when it is done.

On the left are the slots, with the best gain of each. On the right, the options for the one you chose: click to search it at the auction house. `/fu quests`, `/fu dungeons` and `/fu vendedores` work anywhere.

The gain is in points: each stat of the piece times its weight for your role, minus what you are wearing.

It takes the look of **ElvUI** or **EllesmereUI** if you have them, and uses the scan of **Auctionator** when there is one.

## How it was made

Lua, with its own database of where each item comes from. The documents are in Portuguese: [how the code is divided](docs/arquitetura.md), [the points](docs/pontuacao.md), [the sources](docs/fontes.md) and [the tests outside the game](docs/desenvolvimento.md).

## License

[GPL-3.0](LICENSE). The database joins data from LootGoblin and Wishwell Forever, credited in [THIRD_PARTY.md](THIRD_PARTY.md).
