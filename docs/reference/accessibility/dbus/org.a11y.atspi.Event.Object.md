# org.a11y.atspi.Event.Object

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/at-spi-dbus-xml-interfaces/org.a11y.atspi.Event.Object).
:::

## Description

## Signals 

### org.a11y.atspi.Event.Object::PropertyChange



    PropertyChange (
      property s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      value v,
      properties a{sv}
    )

property

unnamed_arg1

unnamed_arg2

value

properties

### org.a11y.atspi.Event.Object::BoundsChanged



    BoundsChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::LinkSelected



    LinkSelected (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::StateChanged



    StateChanged (
      state s,
      enabled i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

state

enabled

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ChildrenChanged



    ChildrenChanged (
      operation s,
      index_in_parent i,
      unnamed_arg2 i,
      child v,
      properties a{sv}
    )

operation

index_in_parent

unnamed_arg2

child

properties

### org.a11y.atspi.Event.Object::VisibleDataChanged



    VisibleDataChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::SelectionChanged



    SelectionChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ModelChanged



    ModelChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ActiveDescendantChanged



    ActiveDescendantChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      child v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

child

properties

### org.a11y.atspi.Event.Object::Announcement



    Announcement (
      unnamed_arg0 s,
      politeness i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

politeness

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::AttributesChanged



    AttributesChanged (
      name s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

name

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::RowInserted



    RowInserted (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::RowReordered



    RowReordered (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::RowDeleted



    RowDeleted (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ColumnInserted



    ColumnInserted (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ColumnReordered



    ColumnReordered (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::ColumnDeleted



    ColumnDeleted (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::TextBoundsChanged



    TextBoundsChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::TextSelectionChanged



    TextSelectionChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::TextChanged



    TextChanged (
      detail s,
      start_pos i,
      length i,
      text v,
      properties a{sv}
    )

detail

start_pos

length

text

properties

### org.a11y.atspi.Event.Object::TextAttributesChanged



    TextAttributesChanged (
      unnamed_arg0 s,
      unnamed_arg1 i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

unnamed_arg1

unnamed_arg2

unnamed_arg3

properties

### org.a11y.atspi.Event.Object::TextCaretMoved



    TextCaretMoved (
      unnamed_arg0 s,
      position i,
      unnamed_arg2 i,
      unnamed_arg3 v,
      properties a{sv}
    )

unnamed_arg0

position

unnamed_arg2

unnamed_arg3

properties
