---
myst:
  html_meta:
    description: Configure how Orca announces cell coordinates, spans and headers and skips blank cells when you navigate tables.
---

# Table navigation preferences

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/orca-preferences-table-navigation).
:::

The following options allow you to customize how Orca behaves when navigating within a table in applications that support Structural Navigation, see {ref}`orca-navigate-the-document-structure`.

## Speak cell coordinates

If checked, Orca announces the coordinates of each cell you navigate to.

**Default value**: checked

## Speak multiple cell spans

If checked, Orca announces how many rows or columns a cell spans when it spans more than one.

**Default value**: checked

## Announce cell header

If checked, Orca announces changes in the header if the headers for the current cell can be determined.

**Default value**: checked

## Skip blank cells

If checked, Orca skips blank cells when you are using {ref}`orca-structural-navigation-commands` to access the table.

**Default value**: not checked
