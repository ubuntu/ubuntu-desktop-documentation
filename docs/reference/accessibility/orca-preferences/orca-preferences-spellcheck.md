---
myst:
  html_meta:
    description: Configure how Orca presents spell checker information, such as spelling misspelled words and suggestions and speaking error context.
---

# Spellcheck preferences

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/orca-preferences-spellcheck).
:::

Orca tries to provide a consistent user experience when interacting with application spell checkers. For applications where this enhanced support has been provided, you will find several options which you can adjust to get the verbosity level that works best for you.
You can have both brief and verbose spell check information

If you normally want very little verbosity when using a spell checker, but occasionally need detailed information about a given error, you can disable these options. When you need additional details, just use Orca's detailed Where Am I command to have Orca present the current error as if all of these options were enabled.

## Spell error

If checked, Orca spells out the misspelled word after speaking it.

**Default value:** Checked

## Spell suggestion

If checked, Orca spells out the suggested correction after speaking it.

**Default value:** Checked

## Present context of error

If checked, Orca speaks the sentence or line from the document in which the error is found.

**Default value:** Checked
