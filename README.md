# Avalonia changes proposed by Quven

This fork of [Avalonia](https://github.com/AvaloniaUI/Avalonia) holds the changes that [Quven](https://quven.tv) offers to the project. Quven itself ships the official Avalonia packages, so nothing here is needed to build or run it.

| Branch | Change |
|---|---|
| [`fix-8240-macos-ax-leak`](../../tree/fix-8240-macos-ax-leak) | Releases the macOS accessibility elements that otherwise stay in memory, as described in [AvaloniaUI/Avalonia#8240](https://github.com/AvaloniaUI/Avalonia/issues/8240) |
| [`fold-ellipsis-on-hard-line-break`](../../tree/fold-ellipsis-on-hard-line-break) | Draws the ellipsis when `MaxLines` or `MaxHeight` cuts a text right after a hard line break |

This `about` branch holds only the page you are reading and the licence text.

## Licence

Avalonia is distributed under the MIT licence, and so are these changes.

## Contact

Write to info@quven.tv about this fork. Bugs in Avalonia belong to the [upstream tracker](https://github.com/AvaloniaUI/Avalonia/issues).
