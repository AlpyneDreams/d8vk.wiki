**If you encounter any issues** (minor or major) on any games at all, please [report a bug!](https://github.com/AlpyneDreams/d8vk/issues/new?template=bug_report.md)


## FAQ

### Which games work with d8vk?
- The overwhelming majority [DirectX 8 games](https://www.pcgamingwiki.com/wiki/List_of_Direct3D_8_games) will work perfectly with d8vk, with only a few exceptions.
    
  - However, if you're running them in Wine or Proton (i.e. in Steam), you may need other workarounds unrelated to d8vk (e.g. using winetricks/protontricks). Always check [ProtonDB](https://www.protondb.com/), the [Wine Application Database](https://appdb.winehq.org/), or elsewhere on the internet to see if any workarounds are needed. Some games may work with d8vk on Windows, but not at all on Wine.

  - Please see our [list of problem games](#currently-broken-games) or our [bug tracker](https://github.com/AlpyneDreams/d8vk/issues) if want to check if a specific game might have issues.

  - Here's just a few games that should work flawlessly on Linux with d8vk:
    | Games                                   |                                 |                                  |                          |
    |-----------------------------------------|---------------------------------|----------------------------------|--------------------------|
    | Another World: 15th Anniversary Edition | Hitman: Contracts               | Need for Speed: High Stakes      | Silent Hill 4: The Room  |
    | ARMA: Cold War Assault                  | Hotline Miami                   | Postal 2                         | The Simpsons: Hit & Run  |
    | Battlefield 1942                        | Killing Floor                   | Railroad Tycoon 3                | Splinter Cell            |
    | Big Rigs: Over the Road Racing          | Mafia                           | Red Faction                      | Thief: Deadly Shadows    |
    | Command & Conquer: Generals             | Max Payne                       | Red Faction II                   | Tony Hawk's Pro Skater 3 |
    | Deus Ex: Invisible War                  | Max Payne 2                     | Sam & Max Save the World         | Tony Hawk's Pro Skater 4 |
    | The Elder Scrolls III: Morrowind        | Metal Gear Solid 2: Substance   | Sam & Max: Beyond Time and Space | Unreal II: The Awakening |
    | Grand Theft Auto III                    | Motor City Online               | Silent Hill 2                    | Unreal Tournament 2004   |
    | Grand Theft Auto: Vice City             | Need for Speed III: Hot Pursuit | Silent Hill 3                    | Warcraft III             |

    - [And many more...](https://github.com/AlpyneDreams/d8vk/wiki/Supported-Games-List) (The full list is no longer updated.)

  - If a game doesn't work with d8vk, but works with other implementations of Direct3D 8, then please [report a bug!](https://github.com/AlpyneDreams/d8vk/issues/new?template=bug_report.md)

### How do I install d8vk?
- See [here](https://github.com/AlpyneDreams/d8vk/wiki/Installation).

### Is d8vk better than WineD3D?
- **<u>Yes</u>**, d8vk is faster and offers better compatibility and stability than WineD3D in the vast majority of cases.

  - If you have an **<u>Intel integrated GPU</u>**, you may find that performance is sometimes worse than WineD3D with its OpenGL backend. This is a problem we've inherited from dxvk and not something we can address. Advancements in the ANV driver in mesa may improve things in the future. It may still be worth your time to try d8vk to compare with WineD3D.

### Is d8vk better than using [d3d8to9](https://github.com/crosire/d3d8to9) with dxvk?
- **<u>Yes</u>**, in most cases d8vk will provide better performance and compatibility than d3d8to9.

  - The goal of d3d8to9 is to directly translate API calls, not to fully support Direct3D 8 or Wine, unlike d8vk, which has more features, better performance and hand-curated configurations for individual games like dxvk. See [here](https://github.com/AlpyneDreams/d8vk/issues/114#issuecomment-1454666013) for more info.

### Can I use d8vk on Windows?
- Yes, however, like dxvk, it is not officially supported. See [here](https://github.com/doitsujin/dxvk/wiki/Windows) for more.

## Currently Broken Games
The following games might work, but last time we tested them, there were either notable issues or they did not work at all.

If a game isn't in this list, and it doesn't have an [open issue](https://github.com/AlpyneDreams/d8vk/issues), then it probably works with d8vk!

- Chaos Legion
- Evil Dead: Hail to the King
- Serious Sam: The First Encounter
- Serious Sam: The Second Encounter
- Shrek 2
- Sonic Heroes
- Splinter Cell: Chaos Theory (Versus Mode)
- Star Wars: Republic Commando (disable Squad Shadows)
- Any game with an [open issue](https://github.com/AlpyneDreams/d8vk/issues)

Fixed in next release:
- Manhunt
