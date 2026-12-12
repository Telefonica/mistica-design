---
title: "Modals"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/modals
---

# Modals

## Alert

An alert is a modal window that prompts the user for acknowledgment.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgegD4AdAOySm0zYorIBcAniRgBeYMB68KAIwCGYANYBzNBACurKPArMQAYgBiAVkMA2QwE49AGim88tflR16AjAAYPAUlv3qMNjKVPyuIJ4emFR+rNIUEJgwaABmJBB4YTRQsKwxvAC++WwssRQcXP4CwmIS-rwJSanpmbQ5eXEUALZyaMrYrEQADmEALB6DAB7tcYMQZNj82BCsYcnYEzBQ09L8EMO6ID7bvCLJoQfGRyB2pXEyEGiwaABKcpzqZDoAHDcdFPxoOSsMjJB6dMIAoFkEhyfgwAAUAFpLt4bBQfABKY6yCATADKVDezQO4wm6MmFEuFOMFN68nhHhsjOZADoAExY651WQKFRqTTaCiQNJoMgs+RKVQaLS-aSFKQlOJIbDJQGdGDcshoMCiPQhfiDT70eidbACbBgOSIvAwGQsxLamAkFlyQaDeiDGGCNQQToejA4fD0fQAfkgsFEADkRgBJZQTZSWZQAKWUg2wACEwDGAIJfHOGHMEABWOZkyjxCageAzAFUY7mZDmAFp4AAiIxzUBzAHk8DmY2ZFDmqABhHNtgBeEBzYAzbYA0guZABxZQ9gCaGZgG5zAFFd02rABHSwZ9KLguCYzKHNuAYAGTAeAAsnuAIo5mn8HsADU3Ga-s8G4QMonhsjmD7NmAHhFh4kYrsYJCWG2bbJoozw5qOyijrWUAxs8ii-oYggjHiK5ts8hgyGyGasBuC4vjIU4xuoObPFQIw9ksn4rnuWHXvOeAeAQL4rm4KATi+BB7lQMYABJtnixhiaOVAeMo54bmyMYbgAajI76mCOVAAOrPHpBAeMWL78IYyRUC+G7POo5aCHplgTOotYkLMkbYDmMDviMG5Om2eATKZnTDvJvovngWqRoY-AAOwZgAzJ0K7yLWel6b+rD8CQJAbs2MjJGAYDJKOyZ4niaTvhmgwZoYD7JpxVAZjmkExu+8kZoozbPBAe6jniuZ6NyjhQM44jpWYHhFLc0hUIEwT8LqIDGGYXyTJNy28FUIjiMA-yAsCoJoOCBxkJaIjwm4nIUPKy1MFISD0JwmAlB9X0lNcIDODA6oICAL4JGa-A9CA+RAA)

### Usage

- Use alerts when you want to provide critical information to the user
- Use short, descriptive and easy-to-understand copywriting. Keep messages short enough to fit on one or two lines to prevent scrolling (80 characters maximum)
- Do not use the alert component to provide feedback about user actions. Use a [snackbar](https://brandfactory.telefonica.com/document/1846#/components/snackbar) instead

### Anatomy

![](https://media.ffycdn.net/eu/telefonica/Nvd6owMGNVUcyy4cry6p.png?cid=frontify-mcp&mod=v1/contain=640x640)

1. **Title** (optional)
2. **Description** (required)
3. **Confirm Action** (required)
4. **Cancel action** (optional)

This type of modal has only one button, if no button label is defined, the default is "Accept".

Native alerts

In native implementations the alert component is automatically transformed in the platform default.

![](https://media.ffycdn.net/eu/telefonica/P7txYCgetDs2ENDTB71D.png?cid=frontify-mcp&mod=v1/contain=640x640)

## Confirm

Confirm is a modal window that prompts the user to confirm or cancel an action.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgegD4AdAOySm0zYorIBcAniRgBeYMB68KAIwCGYANYBzNBACurKPArMQAYgBiAVkMA2QwE49AGim88tflR16AjAAYPAUlv3qMNjKVPyuIJ4emFR+rNIUEJgwaABmJBB4YTRQsKwxvAC++WwssRQcXP4CwmIS-rwJSanpmbQ5eXEUALZyaMrYrEQADmEALB6DAB7tcYMQZNj82BCsYcnYEzBQ09L8EMO6ID7bvCLJoQfGRyB2pXEyEGiwaABKcpzqZDoAHDcdFPxoOSsMjJB6dMIAoFkEhyfgwAAUAFpLt4bBQfABKY6yCATADKVDezQO4wm6MmFEuFOMFN68nhHhsjOZADoAExY651WQKFRqTTaCiQNJoMgs+RKVQaLS-aSFKQlOJIbDJQGdGDcshoMCiPQhfiDT70eidbACbBgOSIvAwGQsxLamAkFlyQaDeiDGGCNQQToejA4fD0fQAfkgsFEADkRgBJZQTZSWZQAKWUg2wACEwDGAIJfHOGHMEABWOZkyjxCageAzAFUY7mZDmAFp4AAiIxzUBzAHk8DmY2ZFDmqABhHNtgBeEBzYAzbYA0guZABxZQ9gCaGZgG5zAFFd02rABHSwZ9KLguCYzKHNuAYAGTAeAAsnuAIo5mn8HsADU3Ga-s8G4QMonhsjmD7NmAHhFh4kYrsYJCWG2bbJoozw5qOyijrWUAxs8ii-oYHjKHIE6RmQkYZvwmAbiuUDKLiZAoC+2AjBmK4ABLKGYC5UDm+7vrxGZ4MoBA9sWeDqCuii1mYo54B46gEBmyhfKo75mC+gkPnu-B4oIOZccYL7KOeIwANQxhuABqMjvqYI5UAA6s8v4EGZe57v2YC1po-BmHge7qB4eIblAXETMOGZUMmzYVgQKCdL+eK2ZYlhUIoyEQCg2A5jA74jBuTqjjGx4oGyw5cb6L54FqkaGPwADsGYAMw9iuzZmLWtkLoMk5kF8LkLngzYvpYbVtlQXx7s8eLJq8o4Zj2maGDGHgbjGih7uOkExu+XEZoozbPBAu14rmejco4UDOOIbVmB4RS3NIVCBME-C6iAxhmF8kzXa9vBVCI4jAP8gLAqCaDggcZCWiI8JuJyFDyq9TBSEg9CcJgJRYzjJTXCAzgwOqCAgC+CRmvwPQgPkQA)

### Usage

- Confirmations should be opened as a result of a user action or critical system event
- Use the confirmation component  for uncommon destructive actions that can’t be undone
- Use short, descriptive and easy-to-understand copywriting. Keep messages short enough to fit on one or two lines to prevent scrolling (80 characters maximum)
- Do not use a confirmation for routine actions

### Anatomy

Confirm-anatomy.png

![](https://media.ffycdn.net/eu/telefonica/Wfss1A7gtWzJxvNAMjaY.png?cid=frontify-mcp&mod=v1/contain=640x640)

1. **Dismiss** (optional)
2. **Title** (optional)
3. **Description** (required)
4. **Confirm action** (required) (Confirm text is also required)
5. **Cancel action** (required) (Cancel text is optional)

This type of modal has only two actions, if no action labels are defined, the defaults are "Cancel" and "Accept". If the “Cancel” copy it’s too similar to the alternative action (“Abandon” for instance), consider using “Not now” to avoid confusion.

Native confirmations

In native implementations the confirmation component is automatically transformed in the platform default.

Confirm-dialog-native.png

![](https://media.ffycdn.net/eu/telefonica/uxnj7UZUTUn9deSQ5mwR.png?cid=frontify-mcp&mod=v1/contain=640x640)

## Dialog

The dialog component is only meant for web implementations. When designing for native, use either an alert or a confirmation.

A dialog is a modal window that allows a higher degree of customization than the alert and confirmation modal dialog variants.

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIAzCNMGAERjIGsAXCABwD4AdAOwoUkAIQgAPCpwCGUKNn4BzALzAAjADYAvn0FDhAZTbSwLCmRn1VADh0D9+pAEES2RYPHLe4GPzYw0bwoATy8fPwCggAsYNyi2MLBpEjAACjUABgzMKIoAWgoATgAmTnEASm9dBwdRAFc2Dn50bABbaTRg+xqHCGaMMjJVVPKKZWqemvlkiEVU4G7JmrZsNhIYeApvAlX17wAaRaX9VuYyaUUNrZAAWTOLmAOj44oTek42AhhxNk3vJzA7zYFH8aFalGk-CgFEgUNW2D6ZCeeheQm+bDQ0k2SC+PzUFAwijqJA63AIUWwlEpIJiFHRmIoAC8+jAkAB6XFsNTcQ4o1E0OgwADqMAARpsMXUYLzUfoyFEIHgAMKQ+gkCVoKUy2UUVz8FjYkQNJoAGQUZiiGCoYXibE4ZHgbLZimIinWADpIK0qmb9eyjY0+r6WDznsdsLDsQBJWFR-gC9orPoAVTIATNiniMNItFUkBItDI7tFmKhWgobNDfJefQBQM2IzG3AowC02peWkq1ZqWjDQgmSwA8pxfBRpgXFH3hGyA00Wu1OgPHGyXG5+Ev2UYTCHuv6JLp2egsLhCMRyLoQPsQGwYqcELcIDgyMY0CAtEA)

### Usage

- Use dialogs when the modal's task is more complex than accepting or canceling
- Use dialogs when any type of rich content is needed to complete the modal's tasks

### Anatomy

![](https://media.ffycdn.net/eu/telefonica/6FpCmfA3vLWA1UREgFHP.png?cid=frontify-mcp&mod=v1/contain=640x640)

1. **Dismiss** (required)
2. **Icon** (optional)
3. **Title** (optional)
4. **Subtitle** (optional)
5. **Description** (required)
6. **Slot** (optional)
7. **Primary action** (optional) (Action label is optional)
8. **Secondary action** (optional) (Action label is optional)
9. **Link action** (optional) (Action label is optional)

When asking for user's data and there is a cancel action and a dismiss, it's important to distinguish between both to prevent the user from losing progress or data.

### Dialog actions

Dialogs can contain up to three actions: primary, secondary and link. These actions follow the structure defined for the [button layout](https://mistica-web.vercel.app/?path=/story/layout-button-layout--default).

## Drawer

The drawer component is only meant for web implementations. When designing for native we recommend to use a modal view.

A drawer is a modal panel that slides in from the right on desktop or the bottom on mobile, used for auxiliary tasks, permanent settings, or additional information that complements the main flow.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwD4AdAOwAI6kptNaGGyAXATxJgF5gwNuwYAjAIZgA1gHM0EAK40o8OpBIQ0ZAHSSZ8pSoDCEGpwnYaMNABoRosVthoAMjABmnNVRABGAAcADzoyUmwoX3t6UTonNBdTTTQ1DS1dZhwXaId2AIgybE5sMx8QD2wgmEiQaNi6NGxZAAtvOgAGOti8CM5msoAmdoHgqNyGZpgm1rK-dvbMZrGYhgBfVZFqFcYAIQgQgIkoZhpZAA1BPwA2VbpD46tZAE1Lm636pABlCxlQw7ABMBrqt3vVGN8pNI-lJAQAOEHjWJIACSNBIVhg0IB-F8YhgnDwMBgNF8oLB7BRaIxdAk6NkNGRnBgAFsyDjwMSmWhfFi4QjtuSGEgCDAgpwBhQAOq9ZpIAD0IrFEsRHzlqPR1jJguFovFFGAsnxEKZAApfD0oH0onQrvMAJS3YLyxV6lUUtVUzVuoWfdEub3sZlWQTtDYCsHMiRBQSw+ZhwXsTC0xSAw2cY0wM0gC1WkB2ugAfgLNrjAYYZmMzQkpxgADVk4CyEaLKbzTLfA6y6EmQEY-HBXKtaJ5RCZEOKZWYDInEEA2BJjJqoI0xms8VOHxrZw0CnO+HRBWqzXBE30y3M7515u8-3yTQJMyBL4NdJfG7x6ICEVN-vGHLJ9O+wfowAHSDOc4LtIS4Gs2EitiAZCKGIV4wFuO4wHuCaHtWhonrB8GIch36oTeAb3o+7Ivm+v7AQwnxIShbryqBM5bExLH7BBU5QVAy74ReICwGQYCNAExRmGhu63mC2HHsAp6rr4QkidgYklCSpG-gw5FPiAVEgO+AYACIwMJoniSSv7MZBrHsTZnFaeokHQSu55ZswZBBmQZCSRh0n1LJuHyfx7nYJ5YU+ZpCY6ZRVivgZNHGWFXk+VZ-72UEwFIBxs6OfO3EuSFvhkJonC+ZhgqBY2RUIaVHb+bEMXFXVCXkrRdC+hAZVpTlWU5Vxi68TBZ5wQJUgWZFth0NuUkBlVeEjfB43qZFFV3g+un6YZjkAIJgBNTHpdxtnhiOPzSFq8p7JlIjypkoJIDtdL0Nw7IAuYNg8tGvjvVyPI5s0b20mAJpzO0ACkdAALR0EMIxBHapK5Eg113EcJyyK8-IfKOUJkP8fJZU9TT0N9HIfdyIB0K9P2cp9VOTNMnBAyQINg4s0N0AAnPDiMgO1KOKJwnBmOg2CRmg3B0KLGDeYIJr5vwFChDVEABMSRloBIhKU1NM1+e1DAAPLq-Qmva59jlXULIs0GLEvcO1w2KSAasa1rOvWh4tJNvmABkft0GajlCubnsh+wAN8YtAkA-VXYMCh0cu4xtTTeh+bFr4X4biRdBqMosAVNYUANeShFJ87bnFQxxHlYWdC+PRRG5zyBcqJ4GKlwndDKeZ6mCD3DCuaN7mmSpakSWn+uZ43IAmWZqkWW3dCF53Jc92XMk0MYmhNvLivKwp1eu6bYf01N3vkH5PdmEZyURcnJ8eSl9fFgrdBK3QwC3O3Rdd1veoYgbZmEHhHUQI8lr7RWuVIe7BizAGmrqMo9sJCS2tDLUyZA1Afy-j-OggDBR-3XtUTePcmyQBUGg7gOwQE0DAQmeokCxrQLMJNdOu44EMAQUgsUZRPhTjMFAahGC7ay2wUHQ+39biEPJMQ4upDwEEJ7sA4WZhXBxQYYwiBNVlpsNgUo0QPCmR8LnrQtRNANE0HilNTB3kcFSPwbIsE8iu5kIjobCkuNeRY08aIKuo9mpdTfkHLhjBMhhI4DwPgghhCGLBPoOQChC5lDQLISQJoADMAwpoDAAKx5Kmn4AA7MUqa7QdB5L5l0bR5JGYtDaL4dmSxaiRPYPEFwgxgihHCFABo6SJBZJybDAYsIinDHKToAALNUtpDBaQk0ZCyCRtMKbLFqYKAAVooLg2APDcFMB9cwZRfoXzmb3MKAQSASG4GUDwfBZytPiaIdYYS-Fgh1EqCgnVODOl1MqZ5f57pwPzK4kuzihRylxp4+U580DtTWkiOUxN6TjjOpCS6cproPWRc9LY8p0BYFwIQYg5Ati1BAH0FkcBEAAFkIA4C4GgkAqwgA)

#### Usage

- Use a drawer for subtasks or auxiliary flows that are not part of the principal flow (e.g., editing preferences, managing subtasks).
- Use drawers for permanent settings or configurations accessible across the app (e.g., account settings, application preferences).
- Use drawers  for supplementary or additional information that supports but doesn’t interfere with the primary task (e.g., help documentation, reference data).

Consider using a sheet or a dialog instead if:

- The actions are simple or contextual and directly related to the primary flow (e.g., confirming actions, selecting options).

#### Anatomy

1. **Dismiss** (optional)
2. **Title** (optional)
3. **Subtitle** (optional)
4. **Description** (required)
5. **Slot** (optional)
6. **Primary action** (optional)
7. **Secondary action** (optional)
8. **Link action** (optional)

#### Accessibility

- It is possible to pass an accessibility label to the dismiss action to better contextualize the action being performed. By default, it is set to "Close."
- The element that triggers the drawer should indicate that a modal panel has been opened.
- It is possible to change the hierarchy of the title semantics; by default, it is a heading level 2.

### Implementation

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegCMXp6Z-tl5ZGoAgmhowQoAdPRhuQAUGsriJTqNXuajAPrmtAAeAJQUKsIUo61xSIkQKzBQAEr2e3EU3NnKagDaTgDqMNVOALr3q+8tfldxwTIUW4aku-yQAElcqUYGD-hRAXwYGBuKdgjcIConA14A0nHD-looDo1ABmABMv3h8LIzFBf2p-0eDMZ-ycVG43D4ZHggkEfTwAxK2So4WqkWskHEOWlA0guUEBGiMEY4mwYGCgly2Hk6uCAFpYGRsCVxII+Bh9RboOEUdgIGahSKxfyOBFmBxBIkAGKCPCvAZkTAlJymAnwz7fcNxKmskQE2Pw8T4AjBapqbhocIwRP-KgYej01kUZnF-zsznc3lanU3DX6-3VAZWD0kAbBPh8QQAfj46KoKkE8iYCj90XlMH1DfHEFysJAYZZEa+UBW7wTYPjLLWa1jW6QgmkmF8C5AOjycEQSuUqr1IE8QA)

### Additional info

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegDMXp6Z-tl5ZGoAgmhowQoAdPRhuQAUGsriJTqNXuajAPrmtAAeAJQUKsIUo61xSKzB3MEhaFB7cRTc2cpqF5cUANpOALIAt-LYYMEUgRC5uXC4myCic5icf3E3DQ2Gq4RyVwgFHen2+YIoTgASjA+ExuBQfskSk4ALqPVYk+7+Fp+B7+WBkMAwvjXCDiO60un+Z6crn+JwAKQg2D8Ly+YTIEHo+JR12+FAIMGC+QJ4igFDAVCOFGkGDA3BICk02SoFEiYKpDycXVcFBK4Vo0RFHAsaA1-1x4hgUMovGRHzlwQtvL5TgAkvQKAoIgwRergn5rGE0OYMLi0PjsoiKNhcnwwlYrlQYHIFPI8sG+f4yRTLTS+cEyFFuByqwEw7lSjBLZctFAdGoAKwANnrbYodmC0imADFgqlqsEwJw1PR51Ex22yMxW+PuT2uU4qNxuHwyPBBII+ngBiUTeE4VFmGyclCBpBcoJFcpGMDvoJcmwVFggAWgZbASnEQR8xgED82gcJ9WwNlBFve9qivDgImYDhBESGdBA-QFgUUAYyEwYkQFMA86SPE8zwvK9ghvO8dAfSJrEgKFvW4d9-i-aIYF-L5ggAoDAzAjgIKgmC4LCKBENZKC0LYjCMElcIcLIPCCK46FYXhGAyIoys9ziOjT3PS9rxUqh2KfPSeL4z9vyEtkRLE4DJLIaToIwOSEKQlDbIfTCNK0nTBDhEpjMo6iQyrGsoBWSkErpTcuREOtLThE82QAGRFFdgAPJBkjy8RCvETgaIoL1CGCao1GhcIYAyvkyE7VJaqoDB6F3PceTM8znHoqzBByZUyAGQCmQgSVpWcwQSAmpVPwARkMABSBopwAJhgBph2MfRggaA6wAAFnW9bqgADmqehLsMPanoaMAoGMegYGMMAtsu4wdAwKcBmOMBMD2wi2SsNAyCOZDxDIAB+EownCPgwygFQYD24dB2+wxDBAl7DHoEDLsHKB1pAu71sHS6QOHQnh2e4d9Eu4IAYAMlfBNuExlRDHZy7juMWCGh+hnnoOkDF2Cam9sHGAwD2imwGHeh1uMUzhoshjL2qPo1TXfUmEGHIf3c74lqgCAwHCXIeMEda7pFgBiKGoRhXKYEEKh7BA3gQL073DJ1sy9fG1i7OqJbXOE-9AK88DIMEICyFa7T6sI-35u7KjaurclktSvd2oeXw92AZ4QECLV8QSU1zSojEQGxKdKiYfPwTbnE8VJYuUvLy4kDw+FeEqorK65cust5NY1jHOfR+kTBfCokAdDyOBEHjq3ghATwgA)
