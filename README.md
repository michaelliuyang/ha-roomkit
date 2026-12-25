# HA RoomKit

[简体中文](README.zh-CN.md) · [Two-room example](examples/two-rooms/README.md) · [Roadmap](docs/roadmap.md) · [Contributing](CONTRIBUTING.md)

**Build a 3D Home Assistant dashboard from your own floor plan, one room at a time.**

![Concept illustration of a warmly lit bedroom next to a dark study. Bedroom on, study off.](docs/images/roomkit.jpg)

> **Project status · Design preview**
>
> This repository contains the design and a worked example. The illustration shows a fictional home. There is no installable card, runnable demo, or application code here yet.

## Two lights, one name

Your bedroom and study both have a light called “Ceiling”. Which one did you leave on?

On the dashboard we're designing, you can see the bedroom lit up, tap the room, and switch off that light. If someone turns it back on at the wall, the room lights up again when Home Assistant reports the change. The study stays dark.

HA RoomKit grew out of a working household prototype. The public project will focus on the pieces other people can reuse to build **their own** homes.

## Start with a sketch

You can try the [two-room walkthrough](examples/two-rooms/README.md) today with pencil and paper or an AI coding assistant. It includes dimensions, two fictional lights, and a few checks for catching a swapped connection before you touch a real device.

| Step | What you bring | What RoomKit aims to provide |
| --- | --- | --- |
| Model one room | Dimensions, door and window positions | A small editable 3D scene and a guide for making changes with an AI assistant |
| Test a light | A name and a position | A simulator for on, off, unavailable, and delayed responses |
| Connect to Home Assistant | One verified light entity | A dashboard card that starts in read-only mode and supports control per light |
| Add a second room | A new sketch and a list of fixtures | Reusable room components, touch navigation, and a whole-home lighting overview |

AI assistance is optional. It helps turn measurements into an editable model. You decide which physical device each fixture represents. Home Assistant handles device integrations and reports state.

## What counts as a first release?

Someone unfamiliar with this project should be able to change the sample room, test its light offline, and connect one real light without sharing a floor plan or credentials. See the [release checklist](docs/roadmap.md).

If you have a tricky layout or a confusing device setup, [open an issue](https://github.com/michaelliuyang/ha-roomkit/issues) with a fictional example. A small sketch and the behavior you expected are enough.

*HA RoomKit is an independent community project for Home Assistant.*
