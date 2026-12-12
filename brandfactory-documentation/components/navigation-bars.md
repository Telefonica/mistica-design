---
title: "Navigation bars"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/navigation-bars
---

# Navigation bars

The navigation bar displays information and actions related to the screen.

Its main uses are to place navigation items and actions, and to show the brand by including its logo or color.

Types:

- Android Navigation
- iOS Navigation
- Web Navigation

## Android

#### Top app bar

This is the standard navigation bar in Android, and it is a native component.

![](https://media.ffycdn.net/eu/telefonica/K6bhJKnetcKPAtsbJoEd.png?cid=frontify-mcp&mod=v1/contain=640x640)

For more information, you can consult Google's [Material Design guidelines.](https://material.io/components/app-bars-top)

#### Large Navigation Bar

This is a Mística component. We will use it instead of the large variant of Android's top app bar.

![](https://media.ffycdn.net/eu/telefonica/X2ktKP3xvckV3EGCLtJg.png?cid=frontify-mcp&mod=v1/contain=640x640)

In this navigation bar, which is of a higher priority than other navigation bars, the title gains prominence. We will use it for the main tabs of an application, but not in secondary or tertiary levels.

Anatomy:

- **Title:** The title appears to the right of the navigation. (Obligatory)
- **Actions:** The actions are located in the top right part of the component. (Optional)

Interaction: Scrolling turns it into a native small top app bar.

#### Custom tabs

![](https://media.ffycdn.net/eu/telefonica/JHq8tYKpXFwyBuw9LzeR.png?cid=frontify-mcp&mod=v1/contain=640x640)

Custom tabs provide more control over the web experience, allowing seamless transitions between native and web views,

- Use Custom Tabs if the app directs users to URLs outside your domain.

Custom tabs use the primary brand color for all brands but Movistar, that at the moment uses the app background color.

## iOS

#### Navigation Bar

This is the standard navigation bar in iOS and it is a native component.

![](https://media.ffycdn.net/eu/telefonica/qFmzjSmK8suq9CTpaETx.png?cid=frontify-mcp&mod=v1/contain=640x640)

For more information, you can consult Apple's [Human Interface Guidelines.](https://developer.apple.com/design/human-interface-guidelines/ios/bars/navigation-bars/)

#### Large Navigation Bar

This is a Mística component. We will use this navigation bar to replace the large title variant of the native iOS navigation bar.

![](https://media.ffycdn.net/eu/telefonica/by4Ph553eLvq7irpSeaN.png?cid=frontify-mcp&mod=v1/contain=640x640)

In this navigation bar, which is of a higher priority than other navigation bars, the title gains prominence. We will use it for the main tabs of an application, but not in secondary or tertiary levels. It doesn't include a navigation icon.

Anatomy:

- **Title:** The title appears to the right of the navigation (required).
- **Actions:** Contextual actions are located in the top right part of the component (optional).

Interaction: Scrolling turns it into a native iOS navigation bar with standard title.

## Web

Unlike native navigation bars, the website has a desktop version and a mobile version.

Types:

- Main Navigation Bar
- Navigation Bar
- Funnel Navigation Bar

#### Main Navigation Bar

This component is built to support the primary navigation bars of public and private websites.

Desktop version

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

The Main Navigation Bar consists of the following elements:

**Top slot:** Optional area for additional content (promotions, banner information, etc.). It is hidden by default.

**Primary Bar**

- **Brand logo:** The logo is located to the left of the component (optional).
- **Main navigation bar items:** Positioned after the logo (required).
- **Secondary navigation bar items:** Slot for secondary navigation items on the right side of the primary bar. Displays a predefined preset but can be customized (optional).

**Divider:** Visual separator between the Main Navigation Bar and the page content below (optional).\
**Menu:** It is a menu that expands when interacting with navigation items and contains second-level navigation items.

**Wide:** Through the wide prop, the component allows spanning the full viewport width.

#### Wide

The **wide** prop controls the width behavior of the Main Navigation Bar. It determines whether the component should stretch to occupy the full viewport width or maintain a constrained width aligned with the content area.

By default, the navigation bar aligns with the main content container, maintaining visual consistency with the page layout. When you need the navigation bar to span edge-to-edge across the screen, you can activate the wide prop.

#### Menu

The Main Navigation Bar component includes a Menu that provides users with a clear and organized way to navigate the site efficiently. This Menu offers two navigation options:

- **Default Menu:** Displays navigation items in a compact box, making it ideal for simpler navigation structures with fewer items or sub-items.
- **Large Menu:** Offers a more spacious layout, better suited for complex navigation structures or when additional space is needed to accommodate more elements.

Both types consist of sections:

- **Section title:** Use when you need to label the section or grouping of items. For informational purposes only (optional).
- **Navigation items:** Interactive elements used for navigation or performing actions (required).

Additionally, both menus support custom content through the slot for further flexibility.

Examples of slots:

![](https://media.ffycdn.net/eu/telefonica/6xEv3HdZfCZUsVvWmbeE.png?cid=frontify-mcp&mod=v1/contain=640x640)

Mobile version

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

Anatomy:

- **Hamburger menu:** Located on the far left, it contains the first-level navigation items of the desktop version (mandatory).
- **Logo:** The logo is located next to the menu (optional).
- **Secondary navigation items:** These are located on the right side of the navigation bar. By default, these items can be represented with icons. Alternatively, custom fragments can be included in this area or within the hamburger menu (optional).

#### Menu

Once expanded, you'll see a menu with the first-level navigation items. The menu is closed using the usual close icon, which is located in the same position as the menu icon.

Navigation items allow users to access a second-level submenu. On the second level, the item can either display a menu or navigate, showing a title at the top with an entry point on the right labeled "View All."

Both menu levels support custom content via the slot for added flexibility.

![](https://media.ffycdn.net/eu/telefonica/MxhyrFxDpB6C9eokgnBD.png?cid=frontify-mcp&mod=v1/contain=640x640)

#### Navigation Bar

This navigation bar is similar to native navigation bars. Its main use is for processes that take place within a dialog.

Desktop

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

![](https://media.ffycdn.net/eu/telefonica/89Y8pa6oznNkGq7nGKGR.png?cid=frontify-mcp&mod=v1/contain=640x640)

Anatomy:

- **Back:** The navigation to go back is located on the far left-hand side (optional).
- **Title:** The page title is located after the back icon (optional).
- **Actions:** The actions are located to the right of the navigation bar, and are represented with an icon (optional).
- **Close**: The close icon is located on the far right-hand side of the actions area (required).

Mobile

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

The anatomy is the same as in the desktop version. However, unlike the desktop version, it is located at the top of the device in full screen mode.

#### Funnel Navigation Bar

We will use this navigation bar for full screen funnels and transactional processes.

Desktop

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

![](https://media.ffycdn.net/eu/telefonica/1Eb4vpEhgGLtXRfXgEPu.png?cid=frontify-mcp&mod=v1/contain=640x640)

Anatomy:

- **Logo:** The logo is located on the left-hand side (required).
- **Secondary navigation items:** These are located to the right of the navigation bar. They consist of an icon or an icon plus text (optional).

Mobile

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

The anatomy is the same as in the mobile version.

In this case, we will get rid of the text in the secondary navigation items.

### Implementation

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Additional info

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)
