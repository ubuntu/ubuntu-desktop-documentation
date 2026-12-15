---
myst:
  html_meta:
    description: Reference for the AT-SPI D-Bus XML interfaces that assistive technologies use to inspect and control UI elements on Ubuntu Desktop.
---

```{tags} Accessibility
```

(at-spi-dbus-xml-interfaces)=
# AT-SPI DBus XML interfaces

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/at-spi-dbus-xml-interfaces/).
:::

AT-SPI (Assistive Technology Service Provider Interface) is the core of an accessibility stack for Ubuntu Desktop. 

It provides a list of methods, signals, and properties provided by a D-Bus service, in an XML format. These methods define what operations an assistive technology can perform or request on UI elements.


:::{toctree}
:maxdepth: 1

org.a11y.atspi.Accessible
org.a11y.atspi.Action
org.a11y.atspi.Application
org.a11y.atspi.Cache
org.a11y.atspi.Collection
org.a11y.atspi.Component
org.a11y.atspi.DeviceEventController
org.a11y.atspi.DeviceEventListener
org.a11y.atspi.Document
org.a11y.atspi.EditableText
org.a11y.atspi.Event.Document
org.a11y.atspi.Event.Focus
org.a11y.atspi.Event.Keyboard
org.a11y.atspi.Event.Mouse
org.a11y.atspi.Event.Object
org.a11y.atspi.Event.Terminal
org.a11y.atspi.Event.Window
org.a11y.atspi.Hyperlink
org.a11y.atspi.Hypertext
org.a11y.atspi.Image
org.a11y.atspi.Registry
org.a11y.atspi.Selection
org.a11y.atspi.Socket
org.a11y.atspi.Table
org.a11y.atspi.TableCell
org.a11y.atspi.Text
org.a11y.atspi.Value
:::
