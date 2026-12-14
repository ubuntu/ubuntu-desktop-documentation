---
myst:
  html_meta:
    description: Reference of keyboard shortcuts for navigating user interfaces, the desktop and windows in Ubuntu Desktop without a mouse.
---

```{tags} Keyboard
```

(keyboard-navigation-shortcuts)=
# Keyboard navigation shortcuts

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/keyboard-navigation-shortcuts).
:::

This page details keyboard navigation for people who cannot use a mouse or other pointing device, or who want to use a keyboard as much as possible.

:::{tip}
If you cannot use a pointing device like a mouse, you can control the mouse pointer using the numeric keypad on your keyboard. See {ref}`click-and-move-the-mouse-pointer-using-the-keypad` for details.
:::

## Navigate user interfaces

:::{list-table}
   :header-rows: 1
   :widths: 1 2

* - Keys
  - Action

* - {kbd}`Tab` and {kbd}`Ctrl+Tab`
  - Move keyboard focus between different controls. {kbd}`Ctrl+Tab` moves between groups of controls, such as from a sidebar to the main content. {kbd}`Ctrl+Tab` can also break out of a control that uses {kbd}`Tab` itself, such as a text area.

    Hold down {kbd}`Shift` to move focus in reverse order.

* - Arrow keys
  - Move selection between items in a single control, or among a set of related controls. Use the arrow keys to focus buttons in a toolbar, select items in a list or grid view, or select a radio button from a group.

* - {kbd}`Ctrl` + Arrow keys
  - In a list or grid view, move the keyboard focus to another item without changing which item is selected.

* - {kbd}`Shift` + Arrow keys
  - In a list or grid view, select all items from the currently selected item to the newly focused item.

    In a tree view, items that have children can be expanded or collapsed, to show or hide their children: expand by pressing {kbd}`Shift+→`, and collapse by pressing {kbd}`Shift+←`.

* - {kbd}`Space`
  - Activate a focused item such as a button, check box, or list item.

* - {kbd}`Ctrl+Space`
  - In a list or grid view, select or deselect the focused item without deselecting other items.

* - {kbd}`Alt`
  - Hold down the {kbd}`Alt` key to reveal *accelerators*: underlined letters on menu items, buttons, and other controls. Press {kbd}`Alt` plus the underlined letter to activate a control, just as if you had clicked on it.

* - {kbd}`Esc`
  - Exit a menu, popup, switcher, or dialog window.

* - {kbd}`F10`
  - Open the first menu on the menu bar of a window. Use the arrow keys to navigate the menus.

* - {kbd}`Shift+F10` or {kbd}`Menu`
  - Pop up the context menu for the current selection, as if you had right-clicked.

* - {kbd}`Ctrl+F10`
  - In the file manager, pop up the context menu for the current folder, as if you had right-clicked on the background and not on any item.

* - {kbd}`Ctrl+PageUp` and\
    {kbd}`Ctrl+PageDown`
  - In a tabbed interface, switch to the tab to the left or right.

* - {kbd}`+` and {kbd}`-`
  - Expand or collapse a tree of items, such as the components list in Software Updater.
:::

## Navigate the desktop

:::{list-table}
   :header-rows: 1
   :widths: 1 2

* - Keys
  - Action

* - The {kbd}`Super` key
  - Switch between the Activities overview and desktop. In the overview, start typing to instantly search your applications, contacts, and documents.

* - {kbd}`Super+Tab`
  - Quickly switch between windows. Hold down {kbd}`Shift` for reverse order.

* - ```{eval-rst}
    :kbd:`Super+``
    ```
  - Switch between windows from the same application, or from the selected application after {kbd}`Super+Tab`.

    This shortcut uses **\`** on US keyboards, where the **\`** key is above {kbd}`Tab`. On all other keyboards, the shortcut is {kbd}`Super` plus the key above {kbd}`Tab`.

* - {kbd}`Ctrl+Alt+Tab`
  - Give keyboard focus to the top bar. In the Activities overview, switch keyboard focus between the top bar, dash, windows overview, applications list, and search field. Use the arrow keys to navigate.

* - {kbd}`Super+Page Up` and\
    {kbd}`Super+Page Down`
  - Switch between workspaces.

* - {kbd}`Alt+F6`
  - Cycle through windows in the same application. Hold down the {kbd}`Alt` key and press {kbd}`F6` until the window you want is highlighted, then release {kbd}`Alt`. This is similar to the {kbd}`Alt`+**\`** feature.

* - {kbd}`Alt+Esc`
  - Cycle through all open windows on a workspace.

* - {kbd}`Super+V`
  - Open the notification list. Press {kbd}`Esc` to close.
:::

## Navigate windows

:::{list-table}
   :header-rows: 1
   :widths: 1 2

* - Keys
  - Action

* - {kbd}`Alt+F4`
  - Close the current window.

* - {kbd}`Alt+F5` or {kbd}`Super+↓`
  - Restore a maximized window to its original size. Use {kbd}`Alt+F10` to maximize. {kbd}`Alt+F10` both maximizes and restores.

* - {kbd}`Alt+F7`
  - Move the current window. Press {kbd}`Alt+F7`, then use the arrow keys to move the window. Press {kbd}`Enter` to finish moving the window, or {kbd}`Esc` to return it to its original place.

* - {kbd}`Alt+F8`
  - Resize the current window. Press {kbd}`Alt+F8`, then use the arrow keys to resize the window. Press {kbd}`Enter` to finish resizing the window, or {kbd}`Esc` to return it to its original size.

* - {kbd}`Shift+Super+Page Up` and\
    {kbd}`Shift+Super+Page Down`
  - Move the current window to a different workspace.

* - {kbd}`Shift+Super+←`
  - Move the current window one monitor to the left.

* - {kbd}`Shift+Super+→`
  - Move the current window one monitor to the right.

* - {kbd}`Alt+F10` or {kbd}`Super+↑`
  - Maximize a window. Press {kbd}`Alt+F10` or {kbd}`Super+↓` to restore a maximized window to its original size.

* - {kbd}`Super+H`
  - Minimize a window.

* - {kbd}`Super+←`
  - Maximize a window vertically along the left side of the screen. Press again to restore the window to its previous size. Press {kbd}`Super+→` to switch sides.

* - {kbd}`Super+→`
  - Maximize a window vertically along the right side of the screen. Press again to restore the window to its previous size. Press {kbd}`Super+←` to switch sides.

* - {kbd}`Alt+Space`
  - Pop up the window menu, as if you had right-clicked on the title bar.
:::
