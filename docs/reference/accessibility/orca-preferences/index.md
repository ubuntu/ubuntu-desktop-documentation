---
myst:
  html_meta:
    description: Reference for Orca preferences that customize screen reader behavior in all applications, such as key echo, speech, Braille and voices.
---

```{tags} Accessibility
```

(orca-preferences)=
# Screen reader preferences

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/).
:::

Orca preferences allow you to customize functionality in Orca which applies to all applications. An example of an Orca preference is key echo because key echo is something that applies to all applications.

Orca preferences can be configured globally or on the application level. Application-level preferences allow you to customize Orca functionality that only applies in certain environments, such as on web pages or in chat applications. As a result, you will only find these options available in the application-specific preferences dialogs and only for those applications to which these options apply. 

## Keyboard shortcuts to open preferences dialogs

::::{tab-set}
:::{tab-item} Laptop layout
:sync: orca-laptop

{kbd}`CapsLock+Space`
: Open Orca's Preferences

{kbd}`Ctrl+CapsLock+Space`
: Open Orca's Preferences for the current application
:::

:::{tab-item} Desktop layout
:sync: orca-desktop

{kbd}`Insert+Space`
: Open Orca's Preferences

{kbd}`Ctrl+Insert+Space`
: Open Orca's Preferences for the current application
:::
::::




## General preferences and profiles

:::{toctree}
:maxdepth: 1

orca-preferences-general
orca-preferences-profile
:::

## Key bindings

Orca's keyboard shortcuts. 

:::{toctree}
:maxdepth: 1

orca-preferences-key-binding
:::

## Voice and speech

Configure the voice used by Orca, what gets spoken, and what gets spoken as you type.
 
:::{toctree}
:maxdepth: 1

orca-preferences-voice
orca-preferences-speech
orca-preferences-key-echo
:::

See also {ref}`add-dictionary-entries`.

## Braille 

Configure Orca's braille display support.
 
:::{toctree}
:maxdepth: 1

orca-preferences-braille
:::

## Text and documents processing


:::{toctree}
:maxdepth: 1
orca-preferences-text-attributes
orca-preferences-table-navigation
orca-preferences-spellcheck
:::


## Chat clients

Configure how Orca behaves when providing access to instant messaging and internet relay chat clients. 

:::{toctree}
:maxdepth: 1

orca-preferences-chat
:::
