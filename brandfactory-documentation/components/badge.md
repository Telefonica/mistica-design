---
title: "Badge"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/badge
---

# Badge

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIyALCPAIQjVjQoHoA+AHQDskpsmXhSoAXAJ4kYAXmDBhIigCMAhmADWAczQQArjyjwKkEkzIA6VRu16DAGgUilTFgBkYAM1FGuIAIwADgAeVKTYUL4OPIrKLjBoAMKkTEYmZuYCOCxRMQEQZNii2BA8PiAe2EEwESA5imjYmtTeFAAMdSJ44aLUZQBMrX3BkY4U1DCNzWV+ra2Y1CPRFAC+y7zcS0iMIQEqUAI8mgAasn4AbMsUu-vYhwCapxcbMUgAyqJq6lS7YDLA58tnjEKG8YFIwKJRjEPLoSCQAOrdBZLYEUHgqAC2Ml8HjQukKZF8UMUJBUSjB0l8ADUVA0VDxRBQ9KICrAiSjgZgVCRdH9NDBRO8VKIYAAKXxcukMgDyuhZ4RgkQovlgHhUsMhIAAlGsOTESglqPT+TSeX9RVyzVqKNIOFQBUKReKQJLsPTRLL5WzahRLbydcSRBAAkUSmRZABtQOKYC+7m8sqq9UkTV2CgioItXwAEU8yc1Kw6qIosb9MDKSjQ9JqaYzWZA9CrBl8hejIlL8fLypA3JFaHRRUwip9dbKAEEU-EB4Jh629cCO2ayjwYJphTOlaPuwA5Vfroct5ZF1GLhPdrECFSbmCZsoAWWqbsPx8UAF1dajOMTgPzBR8nb4PAlNuuhYg0YBKmq5AwNa0hwRQUFkDAFAAPwUOK84iEgST6H2bYIbCCJIvh6JYpSIABLQK7ssWJJkhSvhjhitiavhGIqEE7iHD05F9DRtEUEmGqmrysi-o6Yq+JiLG+NaKFob4ACsvgfgJBpGocMAiX8SF-sKkk9sxuGyapn5AjE1pGPoqq3NUurEth4waM4QTRmATnqNUYkOv+BlATwIFgdgEE+ohyHyd2SDcNqpnAupxo6T5+nOv5gXxMFJnRqR2IgKloHpSFxLmcC24lAAtDw+XgQ5bCGjAzkQEExVYXVDWuZhxgeV5P5JQBIBdD0hrYCQUAYDwkHckhAYdfFmmyLpEnOgN1BDSNY2ZR12XkXlQWFfOzWKIiPSdcNo0wON85ILVHkucVV1ChoQJXdsGxXZkr2ZAoZASFIsjyByVhaDo1lGKKoqwXa-2omQA3ueh4m+c6rrup6rLDlq1pQ8WYAqEh3ZCSmvjwPhGCiLo-bGMkaAWIDNjWQA3G5uPIb4lbVkTJMCuT0RpNTlifHTBiNtWjMdTjeNSZO-b7sOxMdSIpPc5Tph87TwMGBOfbTkOou0eLLO5Xug6y5zZMU7zNMC+rUC7muxu69jzPno+V4IKbSu+OTJCis0ogBGQ8BsGwATBWQoHmJRECiPkbAzH0AAsseDPH1qKa0ACkFBp5nQFlRgAQwMKvgOzEsXLFq4NFl0UA9GUOMkGAoozBnFBlRQAxDEEWqLDE4yTPW9eN838yt1nACcwTd7UowCGQASkuIZQeFIrnTxy3KNDwACSIoYgH3a-Ay8Q94oABWujfdgHjiEkR8MnX514WvIirOsChIAQ4xYjSUqMsjDLeT0n1f+Ho5RoxMndegex+TEjLIAxagFgJVQytqVCFBrKeFslACgRgEbJSkkZBkSolIbRiAdHqQCDLLVWmdcaqCABk9CQRb0gDwV4tAAgACVVywlpOwDgsVnrQJgE9Ngn8YDf1pG6Bkr02DvV4LUEAPQJFwEQHeCAOBvq0gAPq7jwCAZYQA)

## What is a badge?

**A badge is** an element used to indicate the user that there is new information associated with any component in the app.

**A badge is not** an element used to indicate the user the existence of new features in the app. Another element should be used for that objective.

**What is a new feature and new information in the app?**

Let’s explain it with examples:

- New feature: a new area in the app that displays new available plans.
- New information: a new plan is included in that area.
- New feature: a new area in the app that shows the latest mobile phone launches.
- New information: a new mobile launch is included in that area.

The badge definition is split into 2 types of badge:

- Non-numeric badge
- Numeric badge

## Non-numeric badge

### Definition

The non-numeric badge is an element displayed on any component of the app to indicate the user that there is new non-urgent and impersonal information associated with it.

The non-numeric badge is used for:

- **Non-urgent and impersonal use cases**

To indicate the user that is new information available. The new available information is not personal. It is available for a group of users, not for each single user.

- **The non-numeric badge**

Should not send push notifications or other communications to the users. Should not count in the app launcher badge.

### Behavior

**New information is available**

The non-numeric badge is displayed on the element that contains new information. If an element of the screen contains new information, the tab bar should also indicate the new information existence.

![](https://media.ffycdn.net/eu/telefonica/rVqgX8oGWADke2EX736q.png?cid=frontify-mcp&mod=v1/contain=640x640)

**Connection between the badge and the new information**

The non-numeric badge should guide the user to the new information. If the new information is placed at inner navigation levels, the badge should guide the user until the final new information destination (like a breadcrumb).

**Image grid**

![](https://media.ffycdn.net/eu/telefonica/TQHyfBGsJoJqBWTrcmvQ.png?cid=frontify-mcp&mod=v1/contain=640x640)
![](https://media.ffycdn.net/eu/telefonica/M9y2W8mNoXAQVJUymy1t.png?cid=frontify-mcp&mod=v1/contain=640x640)

**Easy to clear**

The non-numeric badge totally disappears when the new information is displayed on the screen or viewed by the user.

### Anatomy

The non-numeric badge has no numbers. It is recommended to place the non-numeric badge on the right or upper right side of the element that is indicating the existence of new information.

## Numeric badge

### Definition

The numeric badge is an element displayed on any component to indicate the user that there is new personal and urgent information - only conversations and personal communications associated with it. **If the value of the numeric badge is 0, it shouldn't be displayed.**

The numeric badge is used for:

- More urgent and personal use cases.
- To indicate the user that is new information available. It is only available for each single user, for example, to inform of new personal communication or conversation.

The numeric badge:

- Should send push notifications or other communications to the users.
- Should count in the app launcher badge.

### Behavior

**New information is available**

The numeric badge is displayed on the element that contains new information, conversations and communications.

If an element of the screen contains new information, conversations and communications, the tab bar should also indicate the new information existence.

The number displayed on each tab should indicate the sum of the total number of new information, conversations and communications distributed on that screen.

**Image grid**

![](https://media.ffycdn.net/eu/telefonica/8hVRbi6KwXXjWNM5fDdy.png?cid=frontify-mcp&mod=v1/contain=640x640)

**Connection between the badge and the new information**

The numeric badge should guide the user to the new information. If the new information is placed at inner navigation levels, the badge should guide the user until the final new information destination (like a breadcrumb).

**Image grid**

![](https://media.ffycdn.net/eu/telefonica/4dguWUZEL1ZJDBg5aW8c.png?cid=frontify-mcp&mod=v1/contain=640x640)
![](https://media.ffycdn.net/eu/telefonica/bqsk4KWVU2if4BqKgXXZ.png?cid=frontify-mcp&mod=v1/contain=640x640)

**Easy to clear**

The numeric badge totally disappears when the new information is displayed on the screen or viewed by the user.

If the user has a numeric badge with number 9 and displays 5 new pieces of information, the badge should be discounted by 5 showing number 4. The same logic is replied in the app launcher.

### Anatomy

The numeric badge has a maximum of 2 digits, from 1 to 9. If the number of new information is more than 9, the numeric number should display a +9.

It is recommended to place the numeric badge on the right or upper right side of the element that is indicating the existence of new information.

![](https://media.ffycdn.net/eu/telefonica/gD3ggpAS5x5QzwFknqBk.png?cid=frontify-mcp&mod=v1/contain=640x640)

### Implementation

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegCMXp6Z-tl5ZGoAgmhowQoAdPRhuQAUGsriJTqNXuajAPrmtAAeAJQUKsIUo61xSIkQKzBQAEr2e3EU3NnKagDaTgDqMNVOALr3q+8tfldxwTIUW4aku-yQAElcqUYGD-hRAXwYGBuKdgjcIConA14A0nHD-looDo1ABmABMv3h8LIzFBf2p-0eDMZ-ycVG43D4ZHggkEfTwAxK2So4WqkWskHEOWlA0guUEBGiMEY4mwYGCgly2Hk6uCAFpYGRsCVxII+Bh9RboOEUdgIGahSKxfyOBFmBxBIkAGKCPCvAZkTAlJymAnwz7fcNxKmskQE2Pw8T4AjBapqbhocIwRP-KgYej01kUZnF-zsznc3lanU3DX6-3VAZWD0kAbBPh8QQAfj46KoKkE8iYCj90XlMH1DfHEFysJAYZZEa+UBW7wTYPjLLWa1jW6QgmkmF8C5AOjycEQSuUqr1IE8QA)

### Additional info

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegDMXp6Z-tl5ZGoAgmhowQoAdPRhuQAUGsriJTqNXuajAPrmtAAeAJQUKsIUo61xSKzB3MEhaFB7cRTc2cpqF5cUANpOALIAt-LYYMEUgRC5uXC4myCic5icf3E3DQ2Gq4RyVwgFHen2+YIoTgASjA+ExuBQfskSk4ALqPVYk+7+Fp+B7+WBkMAwvjXCDiO60un+Z6crn+JwAKQg2D8Ly+YTIEHo+JR12+FAIMGC+QJ4igFDAVCOFGkGDA3BICk02SoFEiYKpDycXVcFBK4Vo0RFHAsaA1-1x4hgUMovGRHzlwQtvL5TgAkvQKAoIgwRergn5rGE0OYMLi0PjsoiKNhcnwwlYrlQYHIFPI8sG+f4yRTLTS+cEyFFuByqwEw7lSjBLZctFAdGoAKwANnrbYodmC0imADFgqlqsEwJw1PR51Ex22yMxW+PuT2uU4qNxuHwyPBBII+ngBiUTeE4VFmGyclCBpBcoJFcpGMDvoJcmwVFggAWgZbASnEQR8xgED82gcJ9WwNlBFve9qivDgImYDhBESGdBA-QFgUUAYyEwYkQFMA86SPE8zwvK9ghvO8dAfSJrEgKFvW4d9-i-aIYF-L5ggAoDAzAjgIKgmC4LCKBENZKC0LYjCMElcIcLIPCCK46FYXhGAyIoys9ziOjT3PS9rxUqh2KfPSeL4z9vyEtkRLE4DJLIaToIwOSEKQlDbIfTCNK0nTBDhEpjMo6iQyrGsoBWSkErpTcuREOtLThE82QAGRFFdgAPJBkjy8RCvETgaIoL1CGCao1GhcIYAyvkyE7VJaqoDB6F3PceTM8znHoqzBByZUyAGQCmQgSVpWcwQSAmpVPwARkMABSBopwAJhgBph2MfRggaA6wAAFnW9bqgADmqehLsMPanoaMAoGMegYGMMAtsu4wdAwKcBmOMBMD2wi2SsNAyCOZDxDIAB+EownCPgwygFQYD24dB2+wxDBAl7DHoEDLsHKB1pAu71sHS6QOHQnh2e4d9Eu4IAYAMlfBNuExlRDHZy7juMWCGh+hnnoOkDF2Cam9sHGAwD2imwGHeh1uMUzhoshjL2qPo1TXfUmEGHIf3c74lqgCAwHCXIeMEda7pFgBiKGoRhXKYEEKh7BA3gQL073DJ1sy9fG1i7OqJbXOE-9AK88DIMEICyFa7T6sI-35u7KjaurclktSvd2oeXw92AZ4QECLV8QSU1zSojEQGxKdKiYfPwTbnE8VJYuUvLy4kDw+FeEqorK65cust5NY1jHOfR+kTBfCokAdDyOBEHjq3ghATwgA)
