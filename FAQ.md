## Why do my borders look weird?

See [issue #406](https://github.com/rivo/tview/issues/406) and [issue #281](https://github.com/rivo/tview/issues/281) for possible solutions. If none of them help, open an issue. Provide a screenshot along with your operating system and terminal application.

## Can I use the default colors of a terminal?

It depends on how the terminal assigns its colors. `tview`'s [default theme](https://pkg.go.dev/github.com/rivo/tview#Styles) only uses ANSI palette colors. If your terminal defines a theme by changing this palette, `tview` will automatically adapt to it. Some terminals don't do this, however, and some do it for some themes but not for others. In those cases, it is not possible for `tview` to adapt its colors as it has no access to that information.

See also [here](https://github.com/gdamore/tcell/issues/292) and [here](https://github.com/rivo/tview/issues/859) for some discussion.