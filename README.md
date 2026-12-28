<picture>
  <source media="(max-width: 640px)" srcset="media/header-phone-en.svg">
  <img src="media/header-en.svg" alt="6kane1, author and developer of Domain OS" width="100%">
</picture>

**English** · [Русский](README.ru.md) · [domainos.dev](https://domainos.dev/) · [Discord](https://discord.gg/wBGsV7WEpm)

I write [**Domain OS**](https://github.com/6kane1/DomainOS), a playbook for Windows 11 Pro (25H2, 26H2), and the two programs around it.

| | |
|---|---|
| [Domain OS](https://github.com/6kane1/DomainOS) | Task files with every registry value, service and app the playbook changes, and **Domain OS Setup**, which installs, checks, updates and undoes them. PowerShell, C++, Python. |
| [Toolbox](https://github.com/6kane1/DomainScheduler) | Sets the priorities of a game's own threads by rules and puts them back when the game closes. Rust core, C++20 window. No driver, no injection. |

```diff
  HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers
- HwSchMode = (not set)
+ HwSchMode = 2
```

Each change is published like this, with the reason, the check and the undo: [all changes](https://domainos.dev/changes.html). How the Windows scheduler, interrupts and the mouse path work under a game, with the test conditions: [articles](https://domainos.dev/articles.html).

Domain OS is made together with **Zero Unflesh (zero_wake)**, co-owner of Domain OS and owner of AerialOS.
