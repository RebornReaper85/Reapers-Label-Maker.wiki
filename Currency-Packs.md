## Import banknote images

Choose **Batch import currency ZIP**. The editor looks through the archive for banknotes. A name like `FAK2026_100.png` gives both currency and value. For a file like `100.png`, include a `currency.lua` listing the denominations. Use the suffix `_front` for a note front or `_atlas` for a texture sheet.

For fans, counterfeit cash and piles, **Build from this currency** uses only that currency's imported notes. It leaves Cleaner Labels' original mixed design intact.

## Tell players which mod they need

Importing images and declaring a required mod are separate steps. More Currencies imports can set requirements automatically. Review them in **Label sets** before exporting.

- **More Currencies** — For AMD, choose `NewCurrencyCore/Currencies/AMD/currency.lua`. Alternatively enter `NewCurrencyCore` and use **Detect currency codes from labels**. Players need the definition and the matching `NewCurrencyAMD_P.pak`.
- **Other currency mods** — Use **Choose required currency.lua** and select the definition under `ue4ss/Mods`. Add further definitions from the same mod if needed. To require just the mod itself, enter its UE4SS folder name.

Check the exported README for the required mod and files before sharing the ZIP.
