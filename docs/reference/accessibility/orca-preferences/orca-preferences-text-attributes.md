---
myst:
  html_meta:
    description: Configure which text attributes Orca speaks or shows in Braille, such as font, style and alignment, and reorder or reset them.
---

# Text attributes preferences

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/orca-preferences-text-attributes).
:::

Text attributes include font, style, alignment, and other formatting features.

## Attributes Table

Each row contains:

- **Attribute Name:** name of the attribute
- **Speak:** whether Orca speaks it ({kbd}`CapsLock+F` or {kbd}`Insert+F`)
- **Mark in Braille:** whether to underline the attribute in braille
- **Present Unless:**  condition to suppress the attribute

Example: To always announce underlined text, clear the **Present Unless** field and check **"Speak**.

## Undoing Changes

Use the **Reset** button (`Alt+R`) to restore table values to initial state.

## Rearranging Attribute Order

- **Move to Top** ({kbd}`Alt+T`)
- **Move Up** ({kbd}`Alt+U`)
- **Move Down** ({kbd}`Alt+D`)
- **Move to Bottom** ({kbd}`Alt+B`)

## Braille Underlining Options

Select how to indicate formatting via dots:

- **None** *(default)*
- **Dot 7**
- **Dot 8**
- **Dots 7 and 8**
