---
myst:
  html_meta:
    description: Manage multiple Orca configurations with profiles, and choose how progress bar updates are spoken, shown in Braille or beeped.
---

# Profiles 

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/orca-preferences/orca-preferences-profile).
:::

The **Profiles** section lets you manage multiple Orca configurations.

**Active Profile**
: combo box to select the current profile.

**Load**
: loads the selected profile.

**Save As**
: saves current settings to a named profile.

**Start-up Profile**
: combo box to set the default profile at Orca launch.

## Progress bar updates

### Speak updates

If enabled, Orca periodically speaks the status of progress bars.  

**Default value:** Checked

### Braille updates

If enabled, progress bar status is displayed on a braille display.  

**Default value:** Not checked

### Beep updates

If enabled, Orca emits beeps that increase in pitch as the progress bar value increases.  

**Default value:** Not checked

### Frequency (secs)

Determines how often updates are presented.  

**Default value:** 10

### Applies to

Choose which progress bars to monitor.

**All**
: all progress bars

**Application**
: progress bars in the active application

**Window**
: progress bars in the active window

**Default value:** Application