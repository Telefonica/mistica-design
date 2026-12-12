---
title: "Cards"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/cards
---

# Cards

A card is a component that displays grouped content on a single topic. It is always displayed inside a box-shaped container.

It is used as the entry point to access more detailed information and it can also start a process for the user to complete.

## Types and sizes

We provide **4 card types**

- Cover Card
- Media Card
- Data Card
- Naked Card

All of them are available in **3 sizes:**

- Display
- Default
- Snap

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcJgApkEoAEBeAfB4AOgHYYYBOMALgK5knLGmkA8OjTLAChQG4CWMAO4AVCBAA2AZwwAzcRACGlPkQDmGAA4RJfZRCJYCIAEYRKlCAFsAtGT6qAFpSMYA9GyLsOwVwCoMAIMUCpp2RGB8GgriGL6uAL5eTMxQfDxJHJKUAJ7iMFjAhCQcJcYKYADWqmQQ1ERQ8BiQ8mSSAHRlldW19QA0GSWCfFCUDo1GAIwADFMApEb9xSVMDjD2TuPg0WDI01M8DmgLAxwQPDBkchCCAJqbCtQWx0sl8YkvpB7LLADKlOUVDCSKJgfLAADMACZ4l9vqQfP4fjA8mALGQMLAMMotPJVABbkIKMh2MqxBInZIAIQgAA8MEMRg4CpDIVMYRSOMwkSjnB84RhxApjMjDCAAMJEqBY7IaGBGDklHjRahg1RUP5KGAMLZkKDCGVykC9DBGSDnMhGNDvfklfRihwKNQwABqyrByCV4hVmFwQPV-0oWtNkv1soWGE93utNqYEA0eiIkgKAG0FctgBG3ZszRdw4GaZRNmKzhcmpKXPFFjGShnIzBNpYYKkFHmYAXNgBZJt8EJgcsgDCVtM1zNe+smkBQJQto1YtuFicAEWnZd1Far1aYtazE6ICgqTdb7YnADl903V1B18PSABdaM29wK5iuak0jwKhEYCW66RadH-JYCgAI8QGSD7fMwACSRDiCoMBAiCYITAAbPEsjUOI4gAOrDKMsI2sAqaTnwwKCtk4ZGLAMgPOIzizkYkh7hoRi3m0QEaKgOgAF4wD6eBFJuTT6Fk35WFoRAwEQlDYPgN5MDmZCNMW5o-lAG5CY2zaNF2zZqRpm5Tv8jTLv8+nyaQe4Hg0GBntZ5l8nC8TJmqlAaoG2p9rqoaGsapolhaIBoLeADcxDyZAiYyaRdkXlgGCue5QY6nqBqWtgWDxUYVmHiAYWeI53wUDQdAYAwhVwly-yVBgB7ZAUPEwOhwLlPkRhaXw1CWC40T2AYppSYGgUEUJGApGkFklFkuRgoJo3LDI+huXwvGbKhGg0s880LUt2FrI4C5GHBB1bdtHD5pQACCx1ENmg25kak3LEBZCqCo1LmFYmyQgALBtp1nW8T0YCN83AI1bRgA6ZCXZQyBTGgbQWAAqhospkBKkhapgADUQIrTAbSSHBoK7FawMvqkPAfhV-LMMIqyNq6diOtFkgweaWMFDRUhNaDo3MMWlgSYNwOZATDUExBZ0dQonDaLofD6KKFgsSA4W02d82y5dwIwKiABKShK6KqHwAAnPKmsxnwQFqj8ZBgKKTiUBokjwK4rgaHwYCSF1bQaA4ZjaK4AAcMyuChMxW1rTAaMVuh5KKPwEzHsdYonYIAAYACRzen+O8ZD0Ow-DiMo2jFyY9jGB4xDxM+1qExHNbNroWpWfS9tsCSGAdjxkr-UgEiCFB4Il6FzA0hQ46aptGnZ1Pq3JQvgzMBM0SPbSfzNovhqlQ798aD5dW8Tk7TL4wXBkmH3v1UVPzlNpCNL6wsfxBn+g7xGiAozr3AiAOxnFIv8MgIB4hAA)

#### Display

This is the biggest size and it is designed to capture the user's attention when the goal is to highlight content visually or create visual impact.

It is intended to show specific information to the user directly and clearly.  As such, we recommend placing it in the upper area or first level of the screen for greater visibility and impact.

#### Default

The most versatile size, designed to adapt to most contexts. It provides a balance between visual and textual content, making it a flexible option for a wide range of use cases.

#### Snap

A compact size designed to display minimal content. Its goal is to enable quick reading and serve as an entry point to deeper layers of information.

## Common elements

All card types **share the same set of common elements**, which are optional and can be combined freely depending on the content type or communication goal:

- **Asset:** 40×40 asset such as a vector or bitmap.
- **Dismiss:** Closes or hides the card.
- **Top actions:** Customizable actions.
- **Tag:** Used to display content states. [Visit tag documentation](https://brandfactory.telefonica.com/document/1846#/components/tag).
- **Pretitle:** Complementary information for the title (e.g., categories).
- **Title:** Include at least a title to ensure hierarchy. Keep it within 2 lines.
- **Description:** Short text giving context or details. Try not to exceed 2 lines.
- **Body slot:** Custom content area. [Check Slot section](https://brandfactory.telefonica.com/document/1846#/components/cards/slot).
- **Bottom actions:** Can include a link, a small button, or both.
- **Footer:** Used to separate content at the bottom of the card. Optionally visible, with customizable background and theming. Includes a **dedicated slot** for custom content. [Check Slot section](https://brandfactory.telefonica.com/document/1846#/components/cards/slot).
- **Media** can be an image or a video, and it can be used in two ways depending on the card type:\
  ◦ Cover Card: As a **background**, occupying the full card.\
  ◦ Media and Naked Cards: As a **positioned element**, placed at the **top**, **left**, or **right** of the card.

#### Aspect ratio

In **Cover Cards**, the image is used as a background, so the **aspect ratio defines the base height** of the entire card. In **Media** and **Naked Cards**, the **aspect ratio applies only to the image**, not to the total height of the card.

If the content height exceeds the height defined by the aspect ratio, the card will grow independently to accommodate the content.

The supported aspect ratios are: **16:9**, **21:9**, **7:10**, **4:3**, **1:1**, or **free**, which allows the height to adapt to the content with no fixed proportion.

All these elements, offer a high level of flexibility, allowing for compositions that adapt to a wide range of use cases, without losing visual or functional consistency.

## Cover Card

It has been is designed to create strong visual impact and draw the user's attention to imagery or audiovisual content.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcJgApkEoAEBeAfB4AOgHYYaREDOALhrAGYCGArgDZUXb7GmkUCWsAEYMATgBkYANxgt4GAiAC2DPkQUAabj0mi+DIlQDyTdgJhyF9Zmw1befAF7n5IK6yq2SPBhQowqFiB8ygDmMJ48ZKJQAIJgVHwQRAAqAJ4ADs6WMIzuETxUEOlxCUkUgURJ4SCaXqRUDCFyjCx+tZHpIv58VCzOLW12GAm9zlQiTDDtPBRMgiN9zQytU0OwFGAifOmlRHLjk9O8LBABGAOrdRgM8YmU+xOXkXQQpzAiSytH569U7wAifEkZg+w0e3xebxEAGUTmcLt9FDAoHoAAoQfi7QKFdL5Ug+TLxABKDFKgQAjPByXiMEiUQw0plAsFGtVvmAmNQIIoAMIQE6ghFDPgUACSRGkIj8D0OwooAHERAwUTADJ9BlcRQAxX7vcWS6XnZYayIcrmKHVQvkC9VPHiQAUANWWk0CAGJGMIoAwaQ6ICJnSxJgAmd2e5U+mpDP0iS1-AMurIgD0ML2R6YAXwA3FpyNQMDogzBOMgANYwVKYXAYMJUaENP5livqWg5azsADa5dSAF00DmvHmaBQABYQADuySKJTuHCwBcTyAUYGiM6SjOqVaw8+yuRsIAHpCHGEqRRLVbwwGzubKNDAqvjyM4hCuKIo6RYDFSgTofQAHjSyx8CERCin8ijlC494GO8NIAFacgkdCpHyMFqlBD6wVGXjXoOt5kPyTCKCQ87ICOMDASOVAXhgyAvpE5GUVQ3xvh+X4-v+NK-jAf6Al0txJIEDpEWo2GRAh1B8MhqF-OhCjvjcMAALSCP444wKq+QZv2N6UHe5FgKWggQH+Jbdi2n6qSwNFLlcAA8PIGUZJlDKQ3ZYMA3YZq5J4MEiHleT5YBOciHmFpMTaVt5VykEkjn6GEHl+HWDYwJFaDRZEOA+cAlkyJlPB2QA9I5MCGcZf7ZV4Ol4XpGB+H08Rmc2GB5SwLZFLsFAtm+qZ9FAnAXDZQx2dCMhlR4MUYO5nkVgVkREH5MABXNPltR5bXzTwdCsCwADqAhUCOPm9YI-Uead-VbaQ4XLcAt3pddGBxSOCUwIGkwecgRA8dR2B4Ml9akml5knr9GU+Z1s4eVDZQAHTKOkqCw0QNH0ZE9r4R2KMfVMwy-T2nAxCISqpHDIrE6TyAo2gPmRAA-M9Ox3HTPByNjzNJB1nNED2h4Y6QXRUEwIgkMAC5FnIOOJi2fx-jQuEC9pW1FVVpA1Ue+ExqifCGe8zWVv9tEjeKLCqMWCn3h55IAGwZtcZsgWBMAQVgy6YSIChqxjdmqOkJjDBky3Lvy-oKBLn33Yu3YZc9RDxUQiXAIDqWPRgqs+XZyS-QAzDgjmvH4BECsV2fy3nI1Fab5vexrBF1RQcIlm1w32Sikg+dQqR9B56MC3DA-QY+UDfAxFEhFRcgACwAAyjzwwiGSEIgQEwRBQIEIghMIyA58GLbBgArIfLbkgA7GfLYz3Dh+02JAsYMZIiwKCCjBukpkUPyAgYFvO97wfYMAAOU+M994YGvlPO+88MxbW9pELOv1gw4FyqmfKpckHwIwMVdutd+bHiKKqVE+gZAlnSCQ6yRs+71X8EDRsChgT8DOjAaEZhhDiCkDIDQGByE-WsvzXgtDU7yTYaICQ0gWDcN4TIOuit675hCBAAAQjcUs54qFDBTsDJcIB+BCDEZwyRNQXDKFUAoOupAipFQwAAaQ0ukYY5EeEUNpKvGCA014JBYBgHoHAeI9DBPoTEdwMCqigBQOGmj-DJGCDAVeVBUBox8lJWitY6FpREfojhEjuEKFMaJLcO4lAqAKVwKagiUraIYSKPgzDWFZPEVw4xeSSnmIETwLaGYWw5xnjPWR+D8KL1LMvNx4TnxrDbO4OQMYIlDJGWvEeQxBBKnXtM0OUo4ZzJXgspRKzFlXGWPGRaCRpBrIFLM1R8z14xDYO8Y5QI7SkB+iEUkDyzn+guUvbZ68AByMAXknMebSZEehAgixYGRKgVB0jlCsekXWsxFBw3SGOQoFAirkjAVPDFWLMCHxngAUgwPiollQlJdEyKSLSAy6o+GSnOMpkQTiKLkHZMQEBFHpxwN8XWglsGinIAAWQgIIPgfR-hSF1jAIk-zWCiHqo4O6s97aq3ZHwEQYB+oCr5bZAWDl1WaotoqjyyrH6XO+VAa0-oPIzM2Xs9l44MxYIQdqogwrRXislfeGVIQ5UiGLta4Atrln6CgCq512CSoGr6FgtAPLQjOF1T7UUCbWaMQnlQE1M8nr4nfBNEkpQ3YgEpNSEArMKAaqLVRaFsKiqpniXDH6VBfx8D-HDSAigiosjCOipEDQipNpbX+JSFBUiKGMiwFSn5DLIsTgoHyGcrhxujAav1KbWRyCTS61N5SyCrs-J7Xd6aqJZpzdcPNxJXkQCLSW+du6K1gCrVCmF8ArH1pMI2-wQ723ci7Qm3t-gGADq-WbYdo7x38inao2dIQ70C0XZEZdBydANFBHZGIKH5X8CcKe+qlaFDVpfXChFRFkWooxBi4MvTKO9PDqqrQcjjzUFEGuEijL7QhSgKiFeL78AYFdXIV1QNYxiv6hZNBsgoKcfDl0oYa9gplXLFxnjkFxYCf4+QYTPq-XiasmCogCm9ZQBkyxSZbBSpGdtN8F6b05CnnSJmGl+YcSsYZdQqo7NmMiFYz2b4VBxwQHZp3VDrH55qfIIJoVMBSTCBYCwLUonkQdSINxmAvg7OvAc61CTgQxBMSIKoWDIAMCyauL5tYIpFAigoKxzzIWBK80c8QLQQsRYkC3dgiNdl27lqoN3O61CBbpAxD0O4P5W3IhpALHEchD423npELYGa5BKSo-vVmpBxyHRHNPGeU8Fs8GPWcBQmKZ6SGOvfB+z1JS-gnIEEcAhYCiQO6QBw4pYB-jkOt3dpAtmjPeRsv7CyZIlPeC9x+-oX4SDoMd4tH96rf2M5dh+T8X5WtBLa9uIIDuwJ8hG0g3WgQbfqn1nuwBBsP1Yp+b8LhuIAWR1drbUAjq7f28T0gR2KS9IJVNh+4wgkvBEIoeA7PtCLkyTAdhjSjGFJMa0stP2H6MwUPzygn4-gAA1kB9Lg1dh+2IVmN2Blr1bYCP7QNF6r4JfKVeG8F4oCBcMc5+J8MpVQSl4m88iLj3d+PCpKJMs4qAKJE7WzthgJnR0PJradaLwnkgSf9ZtYRYiOiVwsDAMgU752MBKQwGfd+f474ZT93qoGhl6rkKtsAW2sfFcC2AB2UXAsm-171ww3Q+gjAmD0WyZvD8FDOi2F356PezBe715EVvk+Z8YCb64MzHhmkgAlXuJf5W2+T-nyG9euSQC7NDQoDfs+t8KEOXc150g983KOZf6ox+T9Xfn88u-e+-kAoeUf8Hs-590j0HvwVEFSMB-R-SIEA0A8Ax-afUAyIERJwCfWfBQVheAhnUA6AmAqfSwEUNiVIPfQEd8anL-fvJ-XcdsPAxfIgzfPXefCgRaXEZfaEOgygjAngSAk-Ngn-YgjGM-XwfwBAmfBQGIXgpfb-agrglvBQSoH6N-KoZglgngefZlCAPfdlRROQ+QufBQXlZ7FwV1dQ+Q+fMAaNZEPQ5fHkYwgabQ-Qlg+fbtNkXQ1NEADgtA5cfdUQddMIPfcwjVP1fjRw5wqAs-TDT2ZfDDUkUQawiA0QgWAIsQqggWZcVcBrDcfgyfBQHkaIa4BrQOTIVIuIjQ0gefNwfcFsBQVfMgpw6IsQ8AJyCqLw2olySo8QjGefJUFEZQ5fEkdoyImAmgrbKgYKPfaEfowYpo+IjGWIq7SYh+dAjAlXacBrCgPIq7BQKcBxG4LqZYmY5ozAkAKQ+whQH5WQsYgozQ1wSrarPAi43wHolwkAY40okAQwH6LI3YW4wIkAfzDox45IALV42cd4k-Io64mrBrK4igKrXwDAAAagwFY0BMn2mJiKqNIB7ARgYCRmQC7Bajam5i6j7H+maIagmg6xgPMh2OyyshRIxhRm6gpO7GwG3BcBc0WPDgADI2SMAABCUcCcNY1zak9WakiGcYuyauF4oCJ2cCCgItIeLCSvRSa2KeOvFgsU8gdlQyHkE4PwKAbTA9CkmMZPc5T9EwJUFgQAlEIiM9WfbDO6Kja0vXBDDAxBcuHAC0vQDBV0rg4qcUmAUvB+RvZo+fBoIrH4xoBE7YkAToboUYPfVLBYe-QUs4hMvfGJWMk4jAmguYFMhg7MnoPoCMiQhfDYLYHmcgks7YN4jM3o+SOEIYus6su4jYgE0I1kxsj4yEeMPfOMLCJE1g9EzE7E1IXTGQAk6sQzZyP8SKEc6yEUmAqOIsHRTsrCTADk42cYgncvNRS2O6Wvf0yfINBoqchQZckQQEYEF+bs3Uf1LHS8kAOc+Qw8xTCqJc682EU4K8qEeqBsh8mA4qLc-cjGX8mff8hoQyQCgnd-O-APSqb0okCcPLagCCn2eC8cCkhMotd0hgGhKFQrJYhXDQpIVLXwL6GiQhFLChHRP-SMYCx-J0v81C9C-M4OEAdHHChIROfCikoiroEilAMizICivhNPRCbkdHfC2ik-eik-YqVCxCqgZC4qKCwFGCwCnBIEf04qVS4nOyGCoPEPEIMPe2SPEcaPMBFUkCrchU6vPc-vLOVeYKPqYsHitLGU4ARRFRQyCyx-MUogM2F4nck1e2SU0CaU2Uj2L2ZotUl6KQFeIgaHKgPUrDY1YAYMZUrlKKsuKgZBTy0sT07K5CgnKuPymuOyoqKcJgRy5hZChciKapJhPoepSXAxHJe8xkopai9kzk0kyysC7cqvXcu2QqngZOcaeIHqx-HgwkRKq9LYhIkALC89aa3+Wa1AwIjclos-Ewb4lwGIbaws9vYtKkOagfEAKeeAHOE6-uAeZAB6PJIAlItq7cIpOw8ORmefM+KkGeI-DAdmPsJM2A4tG2eAAATiutYIBojgySUCAPRGt1KS5KZPmPoKTMktn1GsagSXuvpEeseMWr61yOMVmJrKCEcMeI8MTIpPnwvLiT30dDMA6L7LALRr11AtUWQpZobzupAEYVqUatEWySaVl2XFEt5HWXwowDXImtZvbkTzJ2ElT0SIzyz16Rzzz3JFnnN3MW8tANGj6ussGp1r-KssCpryGopIJzTL6HJHzmiFLmYptotvwAnJfJFvNHRy8NFrNS+VGW1qdtquhrNEKDFoFHMUlrZKdqPCPJ0RFH1HeD8Df3+TvwXGHwMD9o2siADpEvdvWTDqlsjuwRNoGqMuGoPJdpMhjoVDaL4AfD30VGVBrrTvvIdPnO1l1nLBEDT3WVxnTtOKKoAqds5pPyzq0KrobtrrarXLbr1k7pDidETGDF7vkLZvAopJHpAFPLzu6qdr1tUQNpLoLrsmUoeW0ozofjsnPJBAyrPoQSKmPukFPr7uwStpgBtp7JEHttGEdpvpGvLuPI3uvMvrvMePftoCBBBCXtOKfPKgrtHvfrjqlAOP3z2RTr0CbqHsf2gcnOzuDvfo9rMK9qB132bp3qKgHrPowb13XqDu5Dwdzsnu3p-t3or1Ntsp-tICDXWR1hnq7oFHfp7pIaYbIb6tLp4Eob1WEfZuaJQG5poYtGvPwcwAAB8lGoacGxL6G0BVzGGNDfL-KLZi7gAgEjbnS9LyFg9Cs1jo8THVTXUbl3hErZUD0A0RAjSPk4ZxxRACtE57ZbSjLr7TitKTJRGEEsryQXG3GNk5Y6wyokhvQRBUgbGMDkgGBywogugI8egRwXH65+d8xQ0yAnJaBRA1FFBoBixCgIAuTSGwmQnI1fTRHxHCoipcF+9KGV7SxNKipH7z6WmNLM4+nJAutUtgQYBJxXhWh6oxxxwA9n59ZpKCcet71ScBticB520PYkticiGN5vbhkLUKAOxuadBU7u9TBYBzFYiTKhJlhM9TsiU881sta1rDtx5J4oJbmVaztsm89D4z5nmccno-ddLA8TKPIc4p4c4knLbyIkQh80GaATmEWwpxcebO8DBjBznNxoXCoujEhFRV5cQqDFp-IFAEJdZUglI6AJgehddZ9O8lJ1p0jMjiSwSCKT9iiqBcYi1hBFpFo6W9dFK+RJQMjn4uC4ptS7oiTpn+TFjw6gysCITLjl83xITQSqy0TVBNUmB1hbrUWWTNj7zaYz7GZ7MKS5AFkchzZjNxiW6MYDXoYKcbSZWFiuoMBGYHWygjn9XXWWy0BCYLX14rWfobWYC7XTQjyPJmjZGkjdhHrhaajnzGj3X8B7ZA36BrWuDw2ZgRjTKnWZ8Y3n5WN432qXAKBc23qwRJhfqMBLW6BM3bWuDq6IBuX83J9C3Yhkig4w7nqXBm3K2FBeX9BIwa262G2w2uC-H17bTIGT9TygH3gUXFyTzAHwG7ymnSBTzcqrlLV1ko2NrZHRa6HQ77yKTGZZH1l+HExzFzXa2g362Q2s2uCdn0d92WDD2c6T3jWNDz3UWRR66VR0GnbGYAADfR0QJSZecegwZAAAEmoe7uvebpbHg7uvYZ4Dnv9FxkXpeZgIyjQBA6drkAvfnqLBvbPvTeDcm0bfGKRa7zfYwI-eDsUfDu5O5tjolHjs3DPZcE5YFZgMo4feo4nfGIJHzSvSXbqpADE8vVKFnfpeEI8jpX8EOe5uU6X39eii4PImVH0ck+hpDLDuVxACPiJUMDoDoGqeK0E+tezdIGjIwvXoc+YqM5cHjJc+s7vYzZDbs+GGYoY5gO5pzO-fkOM+hGGyQlSHOC6GLEF0cVi-VXzBzlcQMBHC4oo686o9DdAN89mHmH8+nbzPTMwDC6K4LM87HZ864PWE2ErLuAC9AO5pq9LKrJK5cGSAew4BFGuFbArLLIq-vfHZy64JpogGhErTbb125uopLd7eqVgA6NY65KY40a-Z44I2fVrRCCybmB-U7Wzj6BeAKxXCKkhISBXCUnWGAiICKiVHHCKmjKUk6GgEqt2CKjhm26OjmFu7S1Xg1TS26a1CKnpoW+41OAgARnSCnn49AJs8fZo5gLsPG8fUm6uxW5DrDlPZNcy6E+y5YPu029fQe5IyRRRXB-RSAWoxtlo3Zcf1y7hH050Ubg-LasZmZ6xpAHfI09HcG6q-GMEBMEKBSy2GUASYa8fzU7bLa+ltn10sF54pZASfqmUDizjmIrcvsxxdnxnBQ2LEqDQrPq0vl+F8V9SEaZ5+8+E+G-5+N7yyIFLHF5P0l8Nel4pLl6hSSDt+3JV+8Rcr4s17qdIGFQydUBeDd+6dt9UE6eaMwDh6t7p-FeF9csZ7Pyl5Tcq6fAyyKC0-GN5PHHfpT4AahHk5n1PPhfo9R4fnY4oHgc48Qdc60Lr4ToG8t7x5P189PK58d9n25s75-JTfZ50VAa57Drj7b9n2zYWd6bxYgAJaYHSC6Y65dnenRYUtZiCdgqmnUqGczi7hjWAEI+8f9ioA7AJpYpjB+pfCUnUkEFLB6CUgxMpRWXvAyx+gHFR3eFf5gHf-NX+wjwez+ADhrmGANKh-AHCc4QBU8MAcQA-4iByUDdTkHIBBog1oBlQEwPoy-4DhzGBlOQDPAHDRQ-YJgU-kHFlL0Mew8AeANf0lx38qASkGMCOk8YDERw1-JUOkEyD+oXw2AwrLgIHDxIMBJ4KoEAO2xfYoBf4cAW8zOCgCxBxAAgUQGP7EDMgpAk9uQMoE38aBdA9ZAwNJDBQyksAzATAMhzvB4BlpSCMgNQF8DzY+gogNFBA4Zhioe-P0pXDwQyC0A6AaKDUE+Kws4AiAYVIwlQwgAMwQAA)

In this card type, the main focus is the image or video background. Pay special attention to its quality, treatment, and framing to ensure visual consistency and impact.

## Media Card

It is used to display highlighted content and it is always accompanied by an image.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Media position

This card type will allow to change the position of the media element with the following options:

- Top positioned (default)
- Left
- Right

**Media card examples**

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Data Card

This card is specifically designed to display relevant information about the product or service for the user.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Naked Card

This card typology is not delimited by visible background or borders, allowing the content to seamlessly integrate with the rest of the interface elements. In contrast to Media Card, this tipology provides a lighter and more minimalist appearance.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Media

The visual content can be either an image or a video, but unlike other card types, this variant **supports circular images** (not available for videos).\
\
**When using** **circular images, we do not recommend including top actions,** as the layout may become visually unbalanced or constrained.

Both, images and videos can be used as positioned elements, with the following options: top, left, or right.

## Color customization

Some of the card variant allow color customizations in some of their parts:

- **Body:** All card except naked cards allow their bodybackground color to be customized
- **Footer:** All card except naked cards allow their footer background color to be customized
- **Gradient:** Cover cards allow the gradient color to be customized

> Make sure the background color provides sufficient contrast and clear legibility over the content, and that it complies with brand guidelines.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Card grouping

When cards are grouped, their height adjusts to match the tallest one in the group. In these cases, content alignment becomes important to maintain visual consistency across variants and sizes.

Depending on the card type and size, the content aligns to the top or bottom of the available space as the height grows:

- **Cover Card** always aligns content to the **bottom**.
- **Media** and **Naked Card** always align content to the **top**.
- **Data Card** aligns **bottom** in Display, **top** in Default and Snap.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

When cards are inside carousels they also modify their size and alignment properties, check the [carousel documentation](/r/emnMohpee-3_uXAP01Riz7uaN3lRYiGzQa0ZAK1LDz8) for more information.

## Interaction

All cards support different interaction patterns depending on the layout and content.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

There are several ways to define the interactive areas of a card:

- **Full clickable, no actions:** The entire card is tappable (`onPress`), without individual buttons.
- **Only actions:** The card is not interactive; interaction is handled only through buttons.
- **Full clickable with actions:** The whole card is tappable, and buttons are placed inside the footer automatically.
- **Only actions with footer:** No `onPress`; buttons live in the footer area.
- **Full clickable with footer:** The card is tappable, with an active footer (but no separate actions).

A card with `onPress` and actions will show the footer even if the footer is false

In order to decide which action to use, please refer to the Typology chapter included in the [Basic Principles](https://brandfactory.telefonica.com/document/1846#/components/buttons/basic-principles) of the Buttons component.

## Selection mode

This mode lets the user choose one or more cards as options. Tapping a card updates its selection state.

Selection mode applies to all card types: any card can be selectable.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Selector

By default, the selector is Mística's checkbox or radio button, placed at the top-right of the card, but it can be hidden. When hidden, the card communicates the selection solely through the state of its border.

The selector can be replaced with a custom control or repositioned to any of the card's available slots, when the product needs it.

#### Actions are independent

Actions (buttons or links in the card and its footer) keep their own tap target and do not change the selected state. For example, a card can be selected while its action button still takes the user to the shopping cart.

#### Limitations in selection mode

**Top actions and dismiss:** not available in selection mode.

**Video:** in selection mode, the video is replaced by its poster image.

## Slot

Slots inside the component allow the customization of the component content.

Their main function is to offer flexibility and scalability for a component to be adapted to the specific requirements of each product.

They are inserted in the body of the card, between the content and the actions.

Do not abuse and take care making Slots. They are areas that are the responsibility of the product team that generates them. This means that the maintenance of that part of the component will only receive updates at the atomic level, with this being something that may break in future Mística updates.

#### Examples of slots in cards

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Slot alignment

You can align the content of the slot to the content, bottom or space-between

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Accessibility

#### Role

When the card is interactive, it is important to indicate its purpose through its role, whether to perform an action or navigate, so that the user can anticipate the outcome of the interaction.

#### Heading hierarchy

The title hierarchy can be adjusted; by default, it is an h3 (heading level three).\
The pretitle hierarchy is also adjustable; by default, it is a span (not a heading by default).

If you change the default levels, keep the following in mind:

- If there is only one heading, it will be read first.
- If both the pretitle and title are headings, the heading with the highest hierarchy will be read first.
- The pretitle and title cannot share the same heading level.

#### Accessibility label

The accessibility label depends on the interactive area of the card:

- **Card without action (full clickable)**\
  If the card does not include specific actions, the entire card will be tappable. In this case, you can assign an accessibility label to the entire card to provide clear context for its purpose.
- **Card with a button or link**\
  If the card includes actions through buttons or links, the label should be applied to each individual element, including main actions and top actions, to clearly describe what each one does.

#### Image

- When the card includes an image, you can provide alternative text (**alt**) to describe it.
- If the image is used as a background, it will be considered decorative, so the **alt** will be empty by default.

#### Text limitation

Cards support visual text truncation, but it's important to make sure the full content remains accessible to assistive technologies (AT).

#### Slot

Since slots are custom content, there is a risk of compromising accessibility. We recommend consulting the [Accessibility customization](https://brandfactory.telefonica.com/document/1846#/fundamentals/customization/accessibility) section for more details.
