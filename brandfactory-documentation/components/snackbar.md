---
title: "Snackbar"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/snackbar
---

# Snackbar

Snackbars provide messages about app processes at the bottom of the screen. Also known Croutons in iOS.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Usage

#### Success messages

For small and very specific actions where it’s not possible to communicate success implicitly and where a success screen component may be unnecessary (for short processes or those not related with purchases, balance, upgrades, etc.) consider using a Snackbar (Crouton in iOS).

Please use this components sparingly, as we should communicate implicitly the success of any action or process whenever possible.

#### Error messages

iOS and Android guidelines recommend not using alerts and dialogs too frequently, as they should be reserved for high priority messages we want users to see no matter what. For errors of low importance.

We define low importance errors as those that don’t deal with sensitive information or purchases (top up, upgrades, passwords…), for instance a language setting that couldn't be changed or a new group conversation name that couldn’t be set.

#### System messages

We define system messages as those that communicate information that is related to the state of the device and are usually transversal to all sections of the product. for instance, messages related with the lack of connectivity belong to this category.

## Anatomy

- **Message:** A message that provides the user contextual feedback.
- **Action** *(Optional)*: The snackbar action will always dismiss the snackbar when pressed. Depending of the length of the action can be displayed inline with the text or at the bottom-right of the snackbar container.
- **Dismiss** *(Optional)\**: Dismiss is recommended for infinite durations when the action is not required. It can be also used when the duration is different from infinite.

\* When the duration of the Snackbar is set to infinite and there's no action the dismiss will be forced to appear, otherwise it will be optional.

## Duration

- **Default**: The duration by default is 5s, if the snackbar has an action, 10s.
- **Infinite:** The duration can be configured as infinite.

Multiple snackbars can never be shown in the same screen. If more than one snackbar need to be shown simultaneously, closing one should trigger the next one and so on.

## Content

Please use short, descriptive and easy to understand copywriting. Avoid technical jargon and alarming language. Also try to keep messages short enough to fit on one or two lines and keep the component size small enough.

## Positioning

The Snackbar is always placed at the center and at the bottom of the screen. On mobile, it is separated by 8px from the bottom, while on desktop it is separated by 40px.

## Accessibility

- If the snackbar presents **critical actions** (different from dismiss), it can be configured as persistent so that the user can access its content at any time.
- If the snackbar does **not have relevant actions** or the action is a dismiss, it can be displayed for a set amount of time and then auto-dismiss, as its content has already been announced to the user.

### Implementation

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegCMXp6Z-tl5ZGoAgmhowQoAdPRhuQAUGsriJTqNXuajAPrmtAAeAJQUKsIUo61xSIkQKzBQAEr2e3EU3NnKagDaTgDqMNVOALr3q+8tfldxwTIUW4aku-yQAElcqUYGD-hRAXwYGBuKdgjcIConA14A0nHD-looDo1ABmABMv3h8LIzFBf2p-0eDMZ-ycVG43D4ZHggkEfTwAxK2So4WqkWskHEOWlA0guUEBGiMEY4mwYGCgly2Hk6uCAFpYGRsCVxII+Bh9RboOEUdgIGahSKxfyOBFmBxBIkAGKCPCvAZkTAlJymAnwz7fcNxKmskQE2Pw8T4AjBapqbhocIwRP-KgYej01kUZnF-zsznc3lanU3DX6-3VAZWD0kAbBPh8QQAfj46KoKkE8iYCj90XlMH1DfHEFysJAYZZEa+UBW7wTYPjLLWa1jW6QgmkmF8C5AOjycEQSuUqr1IE8QA)

### Additional info

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)
