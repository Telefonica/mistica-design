---
title: "Customization"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/fundamentals/customization
---

# Customization

You may encounter times when you are required to build an experience that isn't covered by core Mística components.

## The happy path

**Personal note**
(no readable text)

The ideal option is to identify all the existing Mística components that can be used to create your desired experience. We're invested in helping you through this process and we have multiple channels where you can contact us directly:

- [Github discussions and Q&A ](https://github.com/Telefonica/mistica-design/discussions)
- [Mística Help Teams channel](https://teams.microsoft.com/l/channel/19%3a68854aea147e4787803aff0e380e1208%40thread.tacv2/Help?groupId=e265fe99-929f-45d1-8154-699649674a40&tenantId=9744600e-3e04-492e-baa1-25ec245c6f10)

Before using custom solutions it's always better to reach the Mística team in case there's something planned in the roadmap or can be included if it's identified as a global need. In addition, some of our component APIs have a lot of flexibility so it may be possible to cover your need.

## Extended needs

The main goal of Mística is to provide the basic elements necessary to cover a standard digital product.

We are aware at Mística that it's impossible to include the more specific needs of products in the core system. That's why we believe it's common for a product to be built with a mix of Core + Extended. A core base of Mística and a customized part to cover the specific needs of that product (we believe in this balance of 80% Core / 20% Extended).

We call this extension of the system in the product the **Extended Library**.

- **Core Library:** Main library of Mística
- **Core Component:** Component that comes from the main library of Mística (e.g., Button)
- **Extended Library:** Library that stores components with specific needs of a product
- **Extended Component:** Atomic construction designed to cover product, design, or business needs of a product. (e.g., Component of a rate table)
- **Extended token:** A design token created to cover a specific component or UI need, that either by logic or by definition a design system token is not covering.

1. Extended library and the extended components are the responsibility of the team that generates them.
2. An extended component must be built with core primitives. (Colors, texts, etc. from Core Lib)
3. We recommend building extended tokens reusing the values of the brand palettes.
4. It is important to have a high level of responsibility when generating extended components in a product. This can greatly impact the scalability and consistency in a brand's product ecosystem.

## Extended components

**Personal note**
(no readable text)

**Personal note**
(no readable text)

Mística provides wide coverage of UI components, but there may be times when you need to build a custom component. This could be because:

- It's not on the Mística roadmap yet or will never be. In these cases, creating a parallel workstream may be necessary to meet your product deadlines.
- It's a unique product experience that doesn't fit into a core component. Mística will not aim to cover every brand and product experience to avoid bloating the Design System.

These custom components can still benefit from Mística in different ways:

- Mística design tokens
- Primitives

Avoid overuse of custom components and be thoughtful when needed. Those components will only receive updates at "atomic" level, leading to possible breaks in future Mística updates.\
\
**Drawing often upon creating custom components can drastically reduce the value of the Design System losing consistencies or improvements.**

## Design tokens

When building custom components you still can use our design tokens to avoid desynchronization between visual styles.

### Extended tokens

Although Mística tokens cover most of the needs a product may have in terms of color or other visual properties, there may be cases where specific tokens need to be created to address scenarios not covered by the default Mística skins.

Mística tokens follow certain implicit rules:

- **Value by color scheme:** For color tokens of this type, the token already contains logic for which value to use in light mode and dark mode.
- **Value by brand:** Each token has a value for every supported brand in the system.

In Mística, we offer **brand palettes** a combination of the brand’s official palette and additional colors derived from it to cover system-specific cases (for example, a hover color). These brand palettes have **no implicit logic** Instead, they are used as a base to build color tokens in Mística.

When building extended tokens, we recommend following the same strategy, use the brand palette as a base in order to build your color extended tokens.

## Primitives

Primitives are low-level UI components that we reuse internally to create core components and are an exceptional tool to create atomic components.

#### Text

Our text presets have a predefined `font-size`, `line-height` and `font-weight` , when needed it's possible to use the text primitive, where those properties can be defined for desktop and mobile devices.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Boxed

Meant for creating containers it works out of the box in inverse contexts or as an inverse container.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Circle

Meant for creating circular containers, its background can be customized to include a `background-color`, a `background-image`, an icon, or any other content such as text.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Image and video

Any media content can be included using these primitives. They allow a high level of configuration of the media content size, `aspect-ratio`, `border-radius,` and so on.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

**Images**

Formats supported are PNG and JPG, both web optimized and with a recommended size of 2.5x - 3x to avoid the image could reduce its quality on a Retina display.

**Videos**

The component also supports MP4 videos without sound. It is recommended that they do not exceed 10 seconds in length and can work in a loop.

It is recommended to use a standard aspect ratio for images and video (16:9, 4:3, 1:1) to keep consistency across the products. But custom ratios are allowed.

**Accessibility tip**

The playback controls should appear if:

- Autoplay is disabled
- The video duration exceeds 5 seconds

We recommend disabling autoplay when the user has **prefers-reduced-motion** enabled.\
\
[See how we have implemented this feature in the hero component.](/r/k10pPO7lMA0G5LfAPUZqPWDAiJmnYpNOAlMrUifzoOE)

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Atomic builds

Each core component or primitive can be used and mixed with custom elements to create more complex solutions that are not provided out-of-the-box in Mística. We use the term "Atomic builds" when referring to this.

### Containers and backgrounds

We have specific color tokens to be used depending on the layer the element is placed:

- `background` tokens: are meant for application or section backgrounds
- `backgroundContainer` tokens: are meant for group content

An example of their usage, change between values and to dark mode to understand their behavior:

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

The available tokens are:

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Accessibility

### Risk of creating custom content

It’s important to consider that **creating custom content may compromise accessibility**.

Since this content falls outside the control of Mística, there is a risk that it may not comply with our accessibility guidelines. This could result in a poor experience for users relying on assistive technologies.

We recommend reviewing and testing any custom content to ensure it remains accessible to all users.
