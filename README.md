# Pepintrie hub

Entry point of the Pepintrie Minecraft server: the map of every repository, which versions go together, the **player guide** and the **farm price calculator**, both published with GitHub Pages from `site/`.

## Repositories

| Repo | What it is | Depends on |
|---|---|---|
| [coin-datapack](https://github.com/Enta12/coin-datapack) | Portrait coins, winner list, netherite draw (`coins:*`) | resource pack |
| [zombie-skins](https://github.com/Enta12/zombie-skins) | Server-wide skin zombies (`zskin:*`) | resource pack |
| [muerte-datapack](https://github.com/Enta12/muerte-datapack) | Muerte Island match (`muerte:*`) | coin-datapack, zombie-skins |
| [phantom-fullmoon-datapack](https://github.com/Enta12/phantom-fullmoon-datapack) | Phantoms spawn only on full moon (`fullmoon:*`) | none |
| [charged-creeper-heads-datapack](https://github.com/Enta12/charged-creeper-heads-datapack) | Mobs killed by a charged creeper drop their head (`charged_creeper_heads:*`) | More Mob Heads (Vanilla Tweaks), loaded before it |
| [coins-texture](https://github.com/Enta12/coins-texture) (to be renamed `pepintrie-resourcepack`) | The server's single resource pack: coins, Pacte seals, zombie skins (ETF) | none |
| [copper-panel](https://github.com/Enta12/copper-panel) | Desktop admin app (SSH, backups, resource pack updates) | none |

## Install on the server

Put the latest release zip of `coin-datapack`, `zombie-skins`, `muerte-datapack`, `phantom-fullmoon-datapack` and `charged-creeper-heads-datapack` in the world's `datapacks/` folder, then `/reload`. The creeper heads pack also needs Vanilla Tweaks' More Mob Heads, loaded before it (`/datapack list`). The resource pack is served by the server (`resource-pack=` in `server.properties`, managed by Copper Panel).

## Community datapacks on the server

From Modrinth, described on the guide page `site/datapacks.html`: Shrieker can summon warden, No Enderman Grief, Bell Finds All Raiders, Armor Statues Datapack, Player Drops Head, Mini Blocks.

## Site

- `site/`: static player guide in English (root) and French (`fr/`), no build step. `site/prices/` is the farm price calculator (French UI), moved here from `minecraft-farm-prices`.
- `.github/workflows/pages.yml` deploys `site/` on every push to `main`. Enable it once in *Settings → Pages → Source: GitHub Actions* (a private repository needs a plan that supports Pages for private repos).
- Preview locally: `python3 -m http.server -d site`.
