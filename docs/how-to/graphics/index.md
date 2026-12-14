---
myst:
  html_meta:
    description: Install NVIDIA GPU drivers, use DKMS packages when standard drivers are unavailable, and monitor and troubleshoot your GPU.
---

(graphics)=
# Graphics

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/how-to/graphical-interface/gpu-drivers/).
:::

You can configure your graphics card (GPU), install drivers and monitor your GPU's performance.

## NVIDIA GPUs

Install the proprietary NVIDIA GPU driver:

:::{toctree}
:maxdepth: 1

install-nvidia-drivers
:::

Install the DKMS packages if standards drivers are unavailable:

:::{toctree}
:maxdepth: 1

build-your-own-nvidia-modules-using-the-dkms-package
:::

Monitor your GPU and troubleshoot common issues:

:::{toctree}
:maxdepth: 1

troubleshoot-nvidia
:::
