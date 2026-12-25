# HA RoomKit

[简体中文](README.zh-CN.md) · [Two-room example](examples/two-rooms/README.md) · [Roadmap](docs/roadmap.md) · [Contributing](CONTRIBUTING.md)

**Build your home with AI. Talk to it in 3D.**

HA RoomKit is a toolkit in development for turning your floor plan into a 3D Home Assistant dashboard. Start with one room and one light.

![Concept illustration of a warmly lit bedroom next to a dark study. Bedroom on, study off.](docs/images/roomkit.jpg)

> **Project status · Design preview**
>
> This repository contains the design and a worked example. The illustration shows a fictional home. There is no installable card, runnable demo, or application code here yet.

## Build with AI

Give an AI coding assistant a sketch and a few measurements. Ask it to model the walls, place a window, and add a ceiling light. Then try a small change, like moving the window half a meter to the left. You can edit the model by hand, too.

You can try the [two-room walkthrough](examples/two-rooms/README.md) today. It includes dimensions, a modeling prompt, and checks for matching each fixture to the right device before you connect real lights.

## Interact with AI · After the first release

Imagine your bedroom and study both have a light called “Ceiling”. Here's how we'd like a conversation with your floor plan to work.

> **You** — Which lights did I leave on?
>
> **RoomKit** — Just the bedroom ceiling light.

The 3D view highlights the bedroom. Say “Turn that one off” and the view zooms in on the selected light. If you've enabled control for it, RoomKit asks Home Assistant to switch it off. The room goes dark once Home Assistant confirms the change.

If the request could refer to either light, RoomKit should ask which one you mean before acting. See the [interaction roadmap](docs/roadmap.md#interact-with-ai).

## From a sketch to a working dashboard

HA RoomKit grew out of a working household prototype. The public project focuses on the pieces you can reuse to build your own dashboard.

| Step | What you bring | What RoomKit aims to provide |
| --- | --- | --- |
| Model one room | Dimensions, door and window positions | A small editable 3D scene and a guide for making changes with an AI assistant |
| Test a light | A name and a position | A simulator for on, off, unavailable, and delayed responses |
| Connect to Home Assistant | One verified light entity | A dashboard card that starts in read-only mode and supports control per light |
| Add a second room | A new sketch and a list of fixtures | Reusable room components, touch navigation, and a whole-home lighting overview |

## What counts as a first release?

Someone unfamiliar with this project should be able to change the sample room, test its light offline, and connect one real light without sharing a floor plan or credentials. See the [release checklist](docs/roadmap.md).

If you have a tricky layout or a confusing device setup, [open an issue](https://github.com/michaelliuyang/ha-roomkit/issues) with a fictional example. A small sketch and the behavior you expected are enough.

*HA RoomKit is an independent community project for Home Assistant.*
