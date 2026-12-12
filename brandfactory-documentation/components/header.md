---
title: "Header"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/header
---

# Header

A header serves to **highlight relevant content** or **as a guide** for the user, either giving greater emphasis to content within the context of a page or as additional information to the content that will then be presented to the user.

We have two different types of headers:

- **Header**
- **Main Section Header**

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

🕹   You can see all the possibilities of this component in [Mística Storybook](https://mistica-web.now.sh/?path=/story/components-headers-header--default)

### Usage

- Use a header to highlight relevant content to the user
- Avoid the combination of [large navigations bars](/r/VsRRIAPfQ0yMh3RW-k7Jg39yk3qSB5hXI85Vr3BErRs) and header in native app environments
- For more conversional content we recommend using the [Main Section Header](/r/zZqhiecEM4xgGgZqO3Vk7DwbZBgMybOyXbp6N2FjCvc) component instead

### Anatomy

- **Tag** *(Optional)*
- **Pre-title** *(Optional)*: The pre title provides the necessary context to understand the title.
- **Title** *(Optional)*: The title provides the main message that we want to communicate to users.
- **Description** *(Optional)*
- **Slot** *(Optional)*
- **Breadcrumbs** *(Optional) \[Only desktop\]*

### Content

#### Language type

When designing a header, we must ask ourselves two questions: what do we want to communicate and how do we want to do it?

- The modularity of elements allows us to use these headers to help users quickly understand information and display the main actions of a screen.
- The type of language we use will range from a more functional language to a more conversational one, which establishes a dialog with the user.

#### Structure

- **Functional**: We can build functional headers in which the elements are arranged in a structured way, allowing the user to identify them quickly and independently.
- **Conversional**: We can design more organic content using conversational language, where the user is provided with all of the information of the message in the same sentence.

The conversational example is using the Main Section Header component.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIB6APgB0A7JKbTRiisgFwE8SYAvMGDsOFFmQAOJAIY94FOiABm-AB5KANKI4yS2AOYMAklxgBbMgqVgYDM2i06KAKwCu3bMp4BhCPbsua3BAmEcQbQZnAAsYQ2igxXA9MAAKAEYABkzMaIoAWgoAVgBOSTUASicGMQoAIxkwAGsDNAg3BigFLljzGAA6bDIAERk0JoBZaBgKAH4KSBIINDJ+hhg3LjQ9ABkIPAoFReXVhubW9s6AQRIHBhkuVhhIjgBfV8Z6GookYwZ9dacSSNQTAdIANleX1qSAAQhA1BQ8NgoD0hABmADs6Khzg4SAAylxGk0gSChAAmAAsuO+tXxBGwXH46RoADEOmBHv49Jwtm4uW4MEgqIzmTBWXixEgABIwGSwNA7OTtLhS2pDP6YMJkGDqsSxBVhIT6mFyo1oCiSDCPcUCJQATXaluJaC8yiUFFt-HtIDZAFUCcYAPIAOQoRGJJAo4Oy5jqntopooHzp9KTafxVCJJOh0qo8LUefxhaRKLRwCxOOL0pzzTJtkpNJrMLFLJofgY2pWD2wPOj3DQAq4QpgIrbEpb0vNiuVPFVyc1XZ1esz9MNipNa-pPxnYWTtWtMG9giUAHFiFAKOZlgxsAwDJoKHL+Pd+koD2IT1ud7-pVO-1qJ03AoaIZG1CgZBqGA1C2GQKBgyQ7F1CgIGUEQQCSVNAMA4AegsAYyCae9QxkPoKAESikgANVYCBPQAHwYz8d3wvp+iIkiyJmSiBBouj8nWPBGOY7ccK9XpCOIhhSPI3ikmDCkPzE8S5gkgiOOk2SeKopRFOU1ScPmJQAGL0iKTQSiKAzDL-YIABJzMs6yQBY39gicqzABqCJRXgwrC3NqRowDccw3FkMwr3vCh5yFK02igYcyBs2yRQA39sPEjMcMyndsvpEU6yaGsRULPMRT+AEYC+EUWEwL4IhANi4EQKYcG4MYAH1Q3wEBXiAA)

### Slots

Slots inside the component allow the customization of the component content.

Their main function is to offer flexibility and scalability for a component to be adapted to the specific requirements of each product.

Do not abuse and take care making Slots. They are areas that are the responsibility of the product team that generates them. This means that the maintenance of that part of the component will only receive updates at the atomic level, with this being something that may break in future Mística updates.

#### Slot position

The header component supports three different slot positions:

- **Default**
- **Bleed**
- **Side by Side** *(Only in desktop)*

Showcase of the different header slot positions

![](https://media.ffycdn.net/eu/telefonica/bouHuzXeEVSUQ3E7FEJG.png?cid=frontify-mcp&mod=v1/contain=640x640)

## Main Section Header

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Usage

On desktop we lack the Navigation Bar component, and therefore we use the Large version in the main tabs of our product's app. The main tab header transfers the composition and visual weight of the app's Large Navigation Bars to the main sections of desktop site,

### Anatomy

- **Title**: The title provides the main message that we want to communicate to users.
- **Description** *(Optional)*: The description amplifies the information.
- **Action** *(Optional)*: This is an interaction element. It allows users to take immediate action and decisions based on contextualized information.

## Accessibility

#### Heading hierarchy

The header's title can adopt any level between **h1** and **h6**. By default, it is an **h2**.\
The header's pretitle can also adopt any level between **h1** and **h6**. By default, it is a **span**.

If you change the default levels, keep the following in mind:

- If there is only one heading, it will be read first.
- If both the pretitle and title are headings, the heading with the highest hierarchy will be read first.
- The pretitle and title cannot share the same heading level.

#### Text limitation

This component allows truncating text, and while the information remains available to assistive technologies (AT), it’s important to note that truncating or limiting text is not considered a good practice in terms of accessibility.

#### Slot

Since this involves custom content, there is a risk of compromising accessibility. Please refer to the previous section to learn more about slots in Headers. We also recommend consulting the [Accessibility customization](https://brandfactory.telefonica.com/document/1846#/fundamentals/customization/accessibility) section for more details.

### Implementation

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Additional info

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)
