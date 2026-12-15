---
myst:
  html_meta:
    description: Configure Orca key echo to choose whether keys, characters, words or sentences are spoken as you type.
---

# Key echo preferences

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/orca-preferences-key-echo).
:::

## Enable key echo

Controls whether key presses are spoken.  

**Default value:** Checked

Enabling this shows additional checkboxes to fine-tune which keys are echoed:

**Enable alphabetic keys**
: a, b, c, etc.  
**Default value:** Checked

**Enable numeric keys**
: 1, 2, 3, etc.  
**Default value:** Checked

**Enable punctuation keys**
: `%, ;, ?`  
**Default value:** Checked

**Enable space**
: {kbd}`Spacebar`  
**Default value:** Checked

**Enable modifier keys**
: {kbd}`Shift`, {kbd}`Ctrl`, {kbd}`Alt`, {kbd}`Meta`  
**Default value:** Checked

**Enable function keys**
: {kbd}`F1` to {kbd}`F12`  
**Default value:** Checked

**Enable action keys**
: {kbd}`Backspace`, {kbd}`Delete`, {kbd}`Return`, {kbd}`Esc`, {kbd}`Tab`, {kbd}`Page Up`, {kbd}`Page Down`, {kbd}`Home`, {kbd}`End`  
**Default value:** Checked

**Enable navigation keys**
: {kbd}`Left`, {kbd}`Right`, {kbd}`Up`, {kbd}`Down` (Also applies when Orca Modifier is held down)  
**Default value:** Not checked

**Enable non-spacing diacritical keys**
: dead keys used for accented letters  
**Default value:** Not checked

### Enable echo by character

Causes Orca to announce the character inserted, not just the key pressed.  

**Default value:** Not checked

:::{note}
Key echo announces what you pressed.  
Character echo announces what was inserted.
:::

## Enable echo by word or sentence

**Echo by word**
: announces the word you just typed  

**Echo by sentence**
: announces the sentence you just typed  

**Default value:** Not checked