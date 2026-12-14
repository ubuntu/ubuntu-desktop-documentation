---
myst:
  html_meta:
    description: Turn on sticky keys to enter keyboard shortcuts one key at a time instead of holding several keys at once.
---

```{tags} Accessibility
```

(turn-on-sticky-keys)=
# Turn on sticky keys

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/accessibility/mobility-impairments/turn-on-sticky-keys).
:::

*Sticky keys* allows you to type keyboard shortcuts one key at a time rather than having to hold down all of the keys at once. For example, the {kbd}`Super+Tab` shortcut switches between windows. Without sticky keys turned on, you would have to hold down both keys at the same time; with sticky keys turned on, you would press {kbd}`Super` and then {kbd}`Tab` to do the same.

You might want to turn on sticky keys if you find it difficult to hold down several keys at once.

1. Open the Activities overview and start typing **accessibility**.
2. Click {guilabel}`Accessibility` to open the panel.
3. Open the {guilabel}`Typing` section.
4. In the {guilabel}`Typing Assist` section, enable the {guilabel}`Sticky Keys` option.

:::{tip}
Select the {guilabel}`Enable by Keyboard` option to turn sticky keys on and off from the keyboard. When this option is selected, you can press {kbd}`Shift` five times in a row to enable or disable sticky keys.

You can also turn sticky keys on and off by clicking the {ref}`accessibility icon <find-the-accessibility-menu>` on the top bar and selecting {guilabel}`Sticky Keys`. The accessibility icon is visible when one or more settings have been enabled from the {guilabel}`Accessibility` panel.
:::

If you press two keys at once, you can have sticky keys turn itself off temporarily to let you enter a keyboard shortcut in the normal way.

For example, if you have sticky keys turned on but press {kbd}`Super` and {kbd}`Tab` simultaneously, sticky keys would not wait for you to press another key if you had this option turned on. It *would* wait if you only pressed one key, however. This is useful if you are able to press some keyboard shortcuts simultaneously (for example, keys that are close together), but not others.

Select {guilabel}`Disable if two keys are pressed together` to enable this behavior.

You can have the computer make a “beep” sound when you start typing a keyboard shortcut with sticky keys turned on. This is useful if you want to know that sticky keys is expecting a keyboard shortcut to be typed, so the next key press will be interpreted as part of a shortcut. Select {guilabel}`Beep when a modifier key is pressed` to enable this.
