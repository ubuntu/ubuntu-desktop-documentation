# org.a11y.atspi.DeviceEventListener

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/at-spi-dbus-xml-interfaces/org.a11y.atspi.DeviceEventListener).
:::

## Description

## Methods

### org.a11y.atspi.DeviceEventListener.NotifyEvent



    NotifyEvent (
      IN event (uiuuisb),
      OUT unnamed_arg1 b
    )

event

unnamed_arg1

## Signals 

### org.a11y.atspi.DeviceEventListener::KeystrokeListenerRegistered



    KeystrokeListenerRegistered (
      listener (souua(iisi)u(bbb))
    )

listener

### org.a11y.atspi.DeviceEventListener::KeystrokeListenerDeregistered



    KeystrokeListenerDeregistered (
      listener (souua(iisi)u(bbb))
    )

listener
