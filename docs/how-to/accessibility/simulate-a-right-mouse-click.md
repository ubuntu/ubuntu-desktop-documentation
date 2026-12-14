---
myst:
  html_meta:
    description: Turn on simulated secondary click to right-click by holding down the left mouse button, and set how long you must hold it.
---

```{tags} Accessibility
```

(simulate-a-right-mouse-click)=
# Simulate a right mouse click

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/accessibility/mobility-impairments/simulate-a-right-mouse-click).
:::

You can right-click by holding down the left mouse button. This is useful if you find it difficult to move your fingers individually on one hand, or if your pointing device only has a single button.

1. Open the Activities overview and start typing **accessibility**.
2. Click {guilabel}`Accessibility` to open the panel.
3. Open the {guilabel}`Pointing & Clicking` section.
4. In the {guilabel}`Click Assist` section, enable the {guilabel}`Simulated Secondary Click` option.

You can change how long you must hold down the left mouse button before it is registered as a right click by changing the {guilabel}`Acceptance Delay`.

To right-click with simulated secondary click, hold down the left mouse button where you would normally right-click, then release. The pointer fills with a different color as you hold down the left mouse button. Once it will change this color entirely, release the mouse button to right-click.

Some special pointers, such as the resize pointers, do not change colors. You can still use simulated secondary click as normal, even if you do not get visual feedback from the pointer.

If you use {ref}`Mouse Keys <click-and-move-the-mouse-pointer-using-the-keypad>`, this also allows you to right-click by holding down the {kbd}`5` key on your keypad.

:::{note}
In the Activities overview, you are always able to long-press to right-click, even with this feature disabled. Long-press works slightly differently in the overview: you do not have to release the button to right-click.
:::
