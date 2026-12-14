# org.a11y.atspi.Registry

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/at-spi-dbus-xml-interfaces/org.a11y.atspi.Registry).
:::

## Description

## Methods

### org.a11y.atspi.Registry.RegisterEvent 



    RegisterEvent (
      IN event s,
      IN properties as,
      IN app_bus_name s
    )

event

properties

app_bus_name

### org.a11y.atspi.Registry.DeregisterEvent 



    DeregisterEvent (
      IN event s
    )

event

### org.a11y.atspi.Registry.GetRegisteredEvents



    GetRegisteredEvents (
      OUT events a(ss)
    )

events

## Signals 

### org.a11y.atspi.Registry::EventListenerRegistered



    EventListenerRegistered (
      bus s,
      path s
    )

bus

path

### org.a11y.atspi.Registry::EventListenerDeregistered



    EventListenerDeregistered (
      bus s,
      path s
    )

bus

path
