# org.a11y.atspi.EditableText

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/reference/graphical-interface/at-spi-dbus-xml-interfaces/org.a11y.atspi.EditableText).
:::

## Description

## Methods

### org.a11y.atspi.EditableText.SetTextContents



    SetTextContents (
      IN newContents s,
      OUT unnamed_arg1 b
    )

newContents

unnamed_arg1

### org.a11y.atspi.EditableText.InsertText 



    InsertText (
      IN position i,
      IN text s,
      IN length i,
      OUT unnamed_arg3 b
    )

position

text

length

unnamed_arg3

### org.a11y.atspi.EditableText.CopyText



    CopyText (
      IN startPos i,
      IN endPos i
    )

startPos

endPos

### org.a11y.atspi.EditableText.CutText 



    CutText (
      IN startPos i,
      IN endPos i,
      OUT unnamed_arg2 b
    )

startPos

endPos

unnamed_arg2

### org.a11y.atspi.EditableText.DeleteText 



    DeleteText (
      IN startPos i,
      IN endPos i,
      OUT unnamed_arg2 b
    )

startPos

endPos

unnamed_arg2

### org.a11y.atspi.EditableText.PasteText



    PasteText (
      IN position i,
      OUT unnamed_arg1 b
    )

position

unnamed_arg1
