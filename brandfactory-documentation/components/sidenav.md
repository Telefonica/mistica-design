---
title: "Sidenav"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/sidenav
---

# Sidenav

The Sidenav is a vertical navigation, placed along the side of the layout. It organizes navigable destinations into sections and items, and can expand or collapse to trade horizontal space for a compact, icon-only view.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Typology

#### Default

The standard sidenav, laid out flush against the edge of the layout, optionally separated from the content by a right divider.

#### Boxed

The sidenav is presented as a floating box detached from the edge. It cannot show the right divider, since the box itself already acts as the separation.

## Anatomy

The Sidenav is a single component, but it is common to see several stacked vertically to form a group. It is organized into three regions, top to bottom:

#### Header

- Logo (optional).
- Collapse / uncollapse action (optional): provided by default; it can be repositioned, but its default render cannot be customized.
- Header slot (optional).

#### Body

- Section title (optional)
- Section divider, top and/or bottom (optional)
- Items (required)

#### Footer

- Footer slot (optional)

#### Body item

An item is a single navigable entry within the sidenav. It can stand alone or belong toa section, and can either navigate directly or contain nested items that expand beneath it. It is made up of:

- Asset (optional when expanded, required when collapsed: it is the only element always visible in the collapsed view)
- Item label (optional): revealed as a tooltip on hover/focus when the sidenav is collapsed
- Selected indicator (appears only on the selected item)
- Right slot (optional): hidden when collapsed
- Chevron (appears only on items with children)

#### Floating panels (collapsed mode)

When the sidenav is collapsed, the children of an item are shown in a floating panel, in one of two forms:

- Dialog panel: a small dialog anchored near the item trigger, listing the children.
- Double panel: a full panel attached to the right of the sidenav, listing the children.

## Behavior

#### Collapse / uncollapse

The sidenav can be expanded or collapsed. By default it starts expanded and the user can

toggle it, but it can also be locked always collapsed or always expanded, with no toggle.

The collapse action is provided by default and can be repositioned, but its default render cannot be customized.

#### Sections

A section can be defined by a title, by a divider (top, bottom, or both), or by both — the divider is independent from the title. When the sidenav is collapsed, the section title is hidden (its space is reserved) while the divider, if defined, stays visible.

#### Nesting and navigation

- A first-level item with children only expands (when the sidenav is expanded); it does not navigate.
- A first-level item without children navigates directly.
- A second-level item (a child) navigates and, in doing so, closes the panel.
- Each nesting level indents the whole item consistently, whether or not it has an asset.

#### Item dropdowns (collapsed mode)

When the sidenav is collapsed, the children of an item open in one of two forms: a dialog panel anchored near the trigger, or a double panel attached to the right of the sidenav.

#### Double panel

Pressing a first-level item with children opens the panel, which sits docked to the right of the sidenav as a second column. It closes when the user selects a child, clicks outside the panel, presses Escape, presses the same item again, or presses another first-level item without children; it refreshes in place when the user presses a different first-level item with children.

## Color customization

The background is customizable: it supports the standard variant backgrounds (Default, Brand, Alternative, Negative, Media) or a custom color, including transparent for the body. The variant automatically adjusts content appearance. Header and footer backgrounds cannot be transparent, since content scrolls beneath them and would become illegible.

> When using a custom color, make sure it provides sufficient contrast against the content and clear legibility, and that it complies with brand guidelines.

## Accessibility

#### Accessible label for items

Items must allow an accessible label. It becomes mandatory when the sidenav is collapsed, because the label is then only exposed visually as a hover/focus tooltip, which isn't reliably available to assistive technology.

#### Accessible label for sections

A section must expose an accessible group label, even when no title is visually shown. Otherwise, screen reader users have no way to perceive that grouping, something sighted users infer visually from dividers and spacing.

#### Hierarchy levels

The nesting levels of items (parents, children) must be defined intentionally, as they determine how the structure is announced.

### Implementation

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Additional info

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)
