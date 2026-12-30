---
title: Fringe projection profilometry (FPP) with plastic slits
summary: Using plastic slits in a fringe projection profilometry system.
weight: 1
image:
  filename: thumbnail-plastic.jpg
  preview_only: true
---

{{< figure
  class="plastic-slit-demo"
  src="plastic-slit-pattern-sequence.gif"
  alt="Animation of the plastic slit assembly cycling through patterns for LED fringe projection."
  caption="Plastic slit masks shape LED illumination into fringe patterns for 3D measurement. This animation illustrates the slit arrangement and pattern sequence used in the system."
  width="1920"
  height="1080"
  loading="lazy"
>}}

This project explores the use of plastic slits in fringe projection profilometry for 3D measurement.

## Related paper

{{< related-publication "/publications/auxiliary-camera-quasi-calibration/" >}}

This paper uses a temporary auxiliary camera to establish a mapping from absolute fringe phase to 3D coordinates, avoiding explicit projector calibration. The auxiliary camera is then removed, leaving a compact single-camera, single-projector system. This flexibility makes the approach suitable for nonstandard projectors such as the plastic-slit system shown above.
