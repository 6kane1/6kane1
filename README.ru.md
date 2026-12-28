<picture>
  <source media="(max-width: 640px)" srcset="media/header-phone-ru.svg">
  <img src="media/header-ru.svg" alt="6kane1, автор и разработчик Domain OS" width="100%">
</picture>

[English](README.md) · **Русский** · [domainos.dev](https://domainos.dev/ru/) · [Discord](https://discord.gg/wBGsV7WEpm)

Я делаю [**Domain OS**](https://github.com/6kane1/DomainOS/blob/main/README.ru.md), плейбук для Windows 11 Pro (25H2, 26H2), и две программы к нему.

| | |
|---|---|
| [Domain OS](https://github.com/6kane1/DomainOS/blob/main/README.ru.md) | Файлы задач с каждым параметром реестра, службой и приложением, которые меняет плейбук, и **Domain OS Setup**: он ставит, проверяет, обновляет и откатывает эти изменения. PowerShell, C++, Python. |
| [Toolbox](https://github.com/6kane1/DomainScheduler/blob/main/README.ru.md) | Выставляет приоритеты собственных потоков игры по правилам и возвращает их, когда игра закрывается. Ядро на Rust, окно на C++20. Без драйвера и внедрения. |

```diff
  HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers
- HwSchMode = (не задано)
+ HwSchMode = 2
```

Так опубликовано каждое изменение, вместе с причиной, проверкой и откатом: [все изменения](https://domainos.dev/ru/changes.html). Как под игрой работают планировщик Windows, прерывания и путь мыши, с условиями замеров: [статьи](https://domainos.dev/ru/articles.html).

Domain OS делается вместе с **Zero Unflesh (zero_wake)**, совладельцем Domain OS и владельцем AerialOS.
