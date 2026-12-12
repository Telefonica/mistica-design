---
title: "Theming"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/fundamentals/theming
---

# Theming

A theme is a collection of design tokens that define how Mística components are displayed.

Each brand supported by Mística shares the same theme base definition\* and only the design token values change. The values applied by each brand are what we call a **skin**.

In most of our documentation examples, you can switch between brand skins using the tabs placed on top of the example container.

*(\*) For some brands, there are extended definitions in the theme. These definitions are tied to extended components that are only available in that brand.*

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgegD4AdAO2AAoOBKCgXkYVgbChUisyAFwopsJEvwodhrUaJIBDAEYwSAGhFqtGsAGsA5mggBXVlEWQSENGQB0xs5Zt2AwhFaSGtisMGgGqkbOsGiKAAYAjAAOAB4UZKS0FAAkwI7OblpRoQC+seFqFJIwyZJ+TjF8YqT5rlU16NgAthpoAJ7laokaUFDB5orMIPEADCkU8QBsKZMDxbwCSoaiSKOYaZK9JDB8wMAUQyNjehSFaNEASsPY1mTwFACcn9ceFla2UN8ijFisUWBEKkgCNVJABmCgYczWTQxPJoE5tWrNNCgrYVISaHQkYq47b0KE1GFgiH0XZUijcADcbEM4ikFHuEDwimUFAJumuYBoJCgGFUa34gg4uJ22EwJP2h2Op3lolGZESml6b0mlloKxVFF1UChnQ1GiqdWsnQk2qmC1mqXiADMYs60PrwXiNCRsOZWABJKqdV4USZgGABUIevFqcwaRJvABMABYBhUQbi6RDybCKJ0YKMrU16idUW4MR1un0cZ6KsA+UT5UgydDKfLckKRRHiZ7m7TDIzmRFWdJw-IAMoHI6KFQVNVmrWhkBOo7JaNqFfVADqaHjtrwu8S69EACsXpJsE7en5IwFbeHI+6QGnDXv5gtVkzWCz-GyoD1THQCBEkoRpZyMExfm8KA3jLdxIK8f4ACFdzsccYHEf8+hfW5oltVh-BgY9KmhOpnFgrFy2hSsel6f1WEwUIyBgT8h1EEdKioGB81keRQIoABtXEzgbW0ABEYCdDQkUkFYKFMYIYKXWApJkyYKGKF8RO0XRbRQjQ7DkhS7FtLRUKgdTNOE3kdJIW0AEESCqNBWHNWUiOfeTFNtb1nNci9GMsrSbMJW0ADkYDjAKPOuYylMmEIovcoLrNEpcAFkC2wDQjO8pd81GHKQA0gYAF0vx-CRpHMGBJAILieLkEggJA7k4uubAyDEgD1kEcDREvJQ4v4PhGkmArssmXh+rUDBJGsFyhANVwVqwwCrBAl8Kh+RCTIoWIfRCHoAFpLCeCNJA4eIYQAVlgcxrhyOCdr+Ox9LQjD-Cw3pigoaYAFJHtySj3HM36boBoHnoQ16oHeqB0Mw2jfpmAHuDKeVii-dNcUGjhOu6tBTF4OaFtUNaWrIbG1Dx4bRrGkAzIMiyQBJ2qyaECgVtcCmNrIb4Yegij6gKcyNOpganSGxSRoZ3zQn85LWflUnFrOF6heLFoNf+Ry-LcxjxdxqWODp0al0Sg2PLZ+bFt54CqdxVXVGALHDDd78ImdzZeyQiBUguUZWHMABNE4UxrGMkEnSC0iGcNw+TSOYwoJAOS5Bs+EmMiYjIQVuI8rMU+AITa2LkLdKXAAZX0qFkzzEj5t5XZKg06wruyl0J0w5Mbh23nt1qrLLipStcbpEi4bAg16n2U7xGU9lMGBehOafuNcBtfqkRVS10EhJ0VZP54hXiFEz4B186TfbN+wOxizqZkzmFNlmK4Buav1w+5A36mDbtQfZZRFxjNwbgPZ57NnTmCA0SAxKyloKEBgMCR6p3Th3R+9UC5NEjDUSYIC8QlykuQFilQ0DWBgGPCeU8uo9QlHPE+2xdjyRXicScaAxj41oUTcBCojh7wnFOGAx9GFCEkA1GAZ83DUI4IkJqs8pSoMgWfAB89l6r2AHI+QN9CQQNETGC+WiSA6N0Ho-RdZuY1TqhIs+lNZFNVcO1CgBMepmPMf-JReIwFuMgTSYBADvGwPoNAtiKc4EIOiMg0JUd0GZ0mBJCQ09ej4IAYvPhSozjczHAfIR1wjSWmtLaRMDA44GQoImSyIj54l20qFJcfgABeyTiqaU5mlbOEBTQmHrhpKh8Yp4z3oYo8xqcz4sI0V-LeQhP5Bj-gQ0B4DUl+MwPM1OwTOQEObDHMwRdmx+2SHSQcrA1g8B7M+EA4iC4IBAOlCAOApA9BAMUIAA)

### Skins

Not all visual properties in our components are available for brand customization in the theme definition. At the moment, each skin can only define the following values:

- Color
- Text-presets `font-weight` from 5 to 10
- Border radius

We're currently working to improve our theming flexibility. You can check the progress [here](https://github.com/Telefonica/mistica-design/issues/845).

## Color

Within a theme, the color type design tokens also vary depending on the following:

- **Color scheme:** Adjustments on the whole interface based on configuration or user preferences.
- **Theme variant/context:** Adjustments at the component level based on configuration.

In order to understand the complexity that represents color inside Mística, we will cover the topic in-depth over the following sections.

### Color scheme

Mística components have built-in support for light and dark modes.

On all Mística implementations, the color scheme can be forced as `light`  or `dark`, or work as  `auto` (OS dependent)

In most of our documentation examples, you can switch between modes using the moon/sun icon button placed on the top left of the example container.

## Variants

In addition to light and dark modes, components are displayed differently depending of the variant and the variant context they're placed

#### Variant context

A container variant defined as `default` /`brand` / `alternative` / `negative` / `media` creates a context. All components placed in this context change to improve contrast.

- **Over brand:** Components that are placed inside a container defined as `brand`.
- **Over alternative:** Components that are placed inside a container defined as `alternative`.
- **Over negative:** Components that are placed inside a container defined as `negative`.
- **Over media:** Components that are placed inside a container with an image in the background and it's defined as `media`

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIyALCPAIQjVjQoHoA+AHQDteko2TLwpUALgE8SMALzBgI0RQBGAQzABrAOZoIAVx5R4FSCSZkAdGs079hgDSLRypiwAyMAGZjjXEAEYABwAPKlJsKD9HHiUVVxg0AGFSJmNTcwtBHBZopwpAiDJsMWwIHl8QT2xgmEiQaNi0bC1qHwoABgalPAixagqAJnaBkKi86hhm1or-dvbMajGYigBfFd5uZaRGUMDVKEEeLQANOX8ANhX8-cOtAE0zy83YpAAlfdKAcV09QLzRHiqAC2sj8ACs9NgwBIALSeNCQsR+f4UVRNVQwkiqZQwEjSKDKCQyPxYnEkZHLWKwTyqPQkMQANVUJD0oJA1Np9IpsVEZUS1FUR1kwDIMDEAGUxKoxDAABR+PowEFM9E8JEgACU60pFGePKQkvUGioezAwouKz1PIobw+EHoejEYjKFEwzNZxPZXk56o4ABFvXSxEg2O9BPbHc6eFb9WHSg6nS63Sy2co0IK6hwAPKYBIqdOGENxiOJ6Mo0S28MJqOu91s5kytCAkq5vzZ3OsBsJZtCGBFu3Vsoxl7FwcxZMevw8GBaaW9ts5vPT2ctvuhgeRoflm2jzfjuuekGCVQLjsUI-YVT9qt74c2tiGzQx69fH6BZ+P41kU3mp4hz96iGOybCGWSbPwWSKGQkjSHICg6tY2g-IYxiyrKGoUDIHAUPB1pkD0YhgNQFCyloYqGjK8ogIqypopeap+BqGG4daJiqKKFB+ByQZ+PA26iBgYh6E2JgpGgliIbYBhQAA3NuYDsTAnEgGmGa8fxFCCcJMTpOJVhGlJhj0AWsnyYpyldk2c6tggGlaSJukSQZyFQAAgvS3bWTAck6rECkcVOM5eepvk8vZOliU5NguQAckFq4+axbEBSAF4nrZoWNGK2nKcJJCyq0YiBGQ8BsGwgRQmQehAhYgS0M6ZBsLMAwACxNcMLUYQArO0ACkFA9f1PAQDCGCBDA0p+IlPLarEKwauhXTOM5dhQOK2AAF4wBUkAdkssQTFMbR+ApJBgLKszzMRMIDQA7CEGr7d0vT9Mpp3nZd-U3UMIzBI99R5II35YhIFSeNIwRPaIzLNDwACSMpAiVb0wGqCRQxQELQdgngSMkaNqjtqONk9awbIoSAEBMtGqmIta03IZESlKlEKtTMAqvR6pas+OzXAc2BHI8lookgcM8CQgtKd+6i-iLmU2mO6DYECaISFQqt4hQNIaDAd6xMrqtoBI25AXuhtq-rit7uKMCQIYasa8yJDa6outW6Itv21Aaum2wY5e2UPvG1b2x7n6gpkawZCay7Ot6xpEdCmgftjknUeh3zewC0cDzAO08tJRWY5uILX6xxQZToDAZBkHI6GYdhPSGHQFjMgkYhUXsLOqAAhIxhdF6IY4UKXPAaBpZulmPGih-7EDBHeIbi5L07PvPi8U2wVNKhzdGCmIIFsGBvD1NR7MICAACyEA4NBaIgCsQA)

In the example above, the buttons are placed in an inverse context (they are "over inverse").

- Use inverse contexts to create contrast between content sections or group featured content.
- In dark mode, the inverse context works as default to reduce cognitive load.
- Inverse containers always use the `backgroundBrand` color token as background color.

#### Variant

Specific components can be rendered in different variants ( `default` / `inverse` / `alternative` ) without being in an context.

**Inverse support**

The components that can be rendered as `inverse` are:

- Highlighted card
- Snap card
- Header
- Navigation bars
- Boxed row

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIyALCPAIQjVjQoHoA+AHQDteko2TLwpUALgE8SMALzBgI0RQBGAQzABrAOZoIAVx5R4FSCSZkAdGs079hgDSLRypiwAyMAGZjjXEAEYABwAPKlJsKD9HHiUVVxg0AGFSJmNTcwtBHBZopwpAiDJsMWwIHl8QT2xgmEiQaNi0bC1qHwoABgalPAixagqAJnaBkKi86hhm1or-dvbMajGYigBfFd5uZaRGUMDVKEEeLQANOX8ANhX8-cOtAE0zy83YpABlMXUNKj2wWWALlbPWIUN4waRgMR5WKePQkEgAdV6i2WwIoPFUAFtZH5PGg9MUyH4oUoSKplGCZH4AGqqJqqHhiCj6MRFWBElHAzCqEh6P5aGBid6qMQwAAUfj6MCxNLpDKiFD8sE8qlhkJAAEp1hzYmVEtR6fyaTy-qKucb1RQZBwqAKhSLxSBJdLadh6Wr7BQzbzNcTRBBAiUymQ5ABtX1KYCe7m8ipKlUkd0UEXBNp+AAiXnjatWXVRokjXpgFWUaHpdQ9ydTIHopcMfhz4fzUeNFW5IrQ6JKmBg8srFQAggmEp2hD2QA3tcCC9GiwqQDwYFphaPezAUxUAHKL5fd+srXN56ctudYwSqVfrucAWVqrr3B9iAF0tajOMTQeDIZPRDC4YioH04bolilKVHiBLsnmFCkuSJCgTKrpyiA4aFnI-KCh89p+JAGIFAuDIIW68qKpmqp+D635MjweoGjARq8nIpozhaVo2hhwpithEC4WUMAES6RH1M23ovnm-qBjwwbAGGlFNoWsakQmF5VhmypkeO+6NhQR4xnOJZlspFQ1gZGkPlOwmzn4bbDjuY4VmuVaDu2I67qZWk6ZZ87bl2dlJg5m7eSubmUc+xJvhySBsEKmhApFOybJFWSbPwWSKGQkjSHICgctY2i6AYRgUKKoosda2WomQPRiGA1BFehdqcY6EzOrKarqha5V5mAqhkDAc5xup8BaRgYh6B2JgpGgli5bYBUANzht1vV6bWdRDbJFAjWNMTpFNVifLNhjGYYC2UUtfVWUOHa2X461QaIW3jbt00HflhhOTZPmnVB51zguS4+bdw0CttE1mHtM1vVAW4A6O31dT1F0gKed4IMDo3jX4Y0kKKrRiIEZDwGwbCBNgYBkHoGIWIEtBiIUbCzAMAAsDPDEzFoAKztAApBQXO8zwEAALQYIEMDCn48OxKJogrOqJUHhMUxVt1JBgKKszzLVQt8wAnCE6pLLEPQAf0c6q+rmu8zrQwjMEhv1HkghkIEpISBUnjSMERtKNyzQ8AAkiKGKE+bfHtj7ogAFZ6Ol2CeBIyQMuHFS-MnaA+2sGyKEgBDNXRAkMlGrVobamGNU6BeteRgJ5NsEC7Dc2BHI8teTkgAc8CQzd9S76h-ACFB+1ogfB8G2HhwkfhAqiAhCOIUh-JGGLN-+fSDFzowaW390gmmwqqIktKRBtohFAAXtiIDO67qgSJBu9D2QvViHIWkvIk2BoGA0hUNgl9yCZu0K4kM7BQGSODOQz0rCrTcHQHej8XgB0gIHHgmAIBkxgCgUkPAABi2BpAACVFywlpGDJgUDJrTVWlccKiDRCRU-t-aQM97oy3uhMfY3cFxyFzqoLQSYJBi1AoEXQGIIDTwABLiygNwmAkUCD8I4OwqCJQxCZT8AQYo0gH671gGQMATQAylB4KBDMBijESV0fdZQegxB01MZ1RB2w7EOPQNgDEtIJBUE8XCCg1AMCeFAnjAmRM2BaGIFoaQFgcLT3fsCfsEITHxIYWwegriyjuM8WgCQrCoIqLEtRMwvVGKlW0lnU+xdEKv2APVcuDocJ4XDoRJCFFd50LzIlIQeSlBz0wAvTK8gKArx4GvM2fgBib29tvHpLx94fCPsweJF8r5kHRIEaxUEeovzfpUhhTCf693-n8IBIDXpgIgRQ4A0D9KGDgXgBB9CQTILKIk-YUoybEK0KQ1gu1KHg2oWWWhszOlsAOSw+JBTURqI0SALR6ixzLL0MoGFV9XjItRZswp6AYDP3iVyEutSy4cQadxJp-Fq4aihUoDps82BJXfGwTucjWFxQbrFNgecpRV2qQlel3TeD1CatyhAIArwQBwOlWkIAVhAA)

- Use inverse components sparingly, high usage can increase cognitive load.
- Use inverse components to attract user attention.

## Density

Configure how much information is displayed on screen

Density is a Mística configuration that lets you adapt the amount of visible content in the interface to the type of product and the context of use. This way, Mística serves both commercial experiences, where generous spacing adds expressiveness, and back-office environments, which need to display more information and make better use of space.

#### Modes and how to choose

An interface is perceived as a single product when its elements share a uniform rhythm. For this reason, each mode adjusts spacing, typography, and element dimensions together.

- **Cozy:** the standard mode of the system and the default value. It prioritizes readability, visual rhythm, and more generous spacing. It is intended for commercial products or when reading is the priority.
- **Compact:** a density level for views with large volumes of data, such as dashboards or extensive lists. It displays more information in less space, making it easier to review and interact with large amounts of data.

The choice depends on each product and how it is used. A single product may need to combine both modes if the user experience requires it.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### How it works

Density is a configuration mode that each skin can enable. A skin can be set to compact or keep cozy. Density can be defined globally, at the product level, or applied in specific contexts. For example, a product can use compact as its general value and keep one area in cozy, or the other way around. Everything inside a region will adopt the mode applied to it.

Avoid mixing densities within the same page. Apply one density (cozy or compact) across the whole product. The only recommended exception is varying density by page type, for example when a product has a public area and a private area with different needs.

#### Density and typography

When switching to compact, the typographic scale stays the same: a dense screen keeps the same hierarchy with smaller sizes. \
The full scale is available in [Typography](https://brandfactory.telefonica.com/document/1846#/fundamentals/typography).

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Density is not small

These are distinct concepts that work together. Small is a size variant of some components and is used to establish visual hierarchy. Density is a skin configuration that depends on the type of product.

For this reason, both cozy and compact can contain small components and default components. The density mode does not change the size of a component by itself, and using a small component does not change the density mode.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Spacing distribution

Density alone does not determine spacing between elements. To organize information blocks on screen, Mística establishes a vertical rhythm with three levels of depth, applied to the body of the screen on both desktop and mobile. This rhythm is the same in cozy and compact. Each product decides how to apply that spacing to its elements and how they relate to one another. This decision depends on each product, not only on choosing cozy or compact.

Vertical rhythm: [Spacing](https://brandfactory.telefonica.com/document/1846#/fundamentals/spacing)
