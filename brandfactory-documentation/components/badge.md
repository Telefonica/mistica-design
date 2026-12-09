---
title: "Badge"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/badge
---

# Badge

# Badge

### Interactive demo

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIyALCPAIQjVjQoHoA+AHQDskpsmXhSoAXAJ4kYAXmDBhIigCMAhmADWAczQQArjyjwKkEkzIA6VRu16DAGgUilTFgBkYAM1FGuIAIwADgAeVKTYUL4OPIrKLjBoAMKkTEYmZuYCOCxRMQEQZNii2BA8PiAe2EEwESA5imjYmtTeFAAMdSJ44aLUZQBMrX3BkY4U1DCNzWV+ra2Y1CPRFAC+y7zcS0iMIQEqUAI8mgAasn4AbMsUu-vYhwCapxcbMUgAyqJq6lS7YDLA58tnjEKG8YFIwKJRjEPLoSCQAOrdBZLYEUHgqAC2Ml8HjQukKZF8UMUJBUSjB0l8ADUVA0VDxRBQ9KICrAiSjgZgVCRdH9NDBRO8VKIYAAKXxcukMgDyuhZ4RgkQovlgHhUsMhIAAlGsOTESglqPT+TSeX9RVyzVqKNIOFQBUKReKQJLsPTRLL5WzahRLbydcSRBAAkUSmRZABtQOKYC+7m8sqq9UkTV2CgioItXwAEU8yc1Kw6qIosb9MDKSjQ9JqaYzWZA9CrBl8hejIlL8fLypA3JFaHRRUwip9dbKAEEU-EB4Jh629cCO2ayjwYJphTOlaPuwA5Vfroct5ZF1GLhPdrECFSbmCZsoAWWqbsPx8UAF1dajOMTgPzBR8nb4PAlNuuhYg0YBKmq5AwNa0hwRQUFkDAFAAPwUOK84iEgST6H2bYIbCCJIvh6JYpSIABLQK7ssWJJkhSvhjhitiavhGIqEE7iHD05F9DRtEUEmGqmrysi-o6Yq+JiLG+NaKFob4ACsvgfgJBpGocMAiX8SF-sKkk9sxuGyapn5AjE1pGPoqq3NUurEth4waM4QTRmATnqNUYkOv+BlATwIFgdgEE+ohyHyd2SDcNqpnAupxo6T5+nOv5gXxMFJnRqR2IgKloHpSFxLmcC24lAAtDw+XgQ5bCGjAzkQEExVYXVDWuZhxgeV5P5JQBIBdD0hrYCQUAYDwkHckhAYdfFmmyLpEnOgN1BDSNY2ZR12XkXlQWFfOzWKIiPSdcNo0wON85ILVHkucVV1ChoQJXdsGxXZkr2ZAoZASFIsjyByVhaDo1lGKKoqwXa-2omQA3ueh4m+c6rrup6rLDlq1pQ8WYAqEh3ZCSmvjwPhGCiLo-bGMkaAWIDNjWQA3G5uPIb4lbVkTJMCuT0RpNTlifHTBiNtWjMdTjeNSZO-b7sOxMdSIpPc5Tph87TwMGBOfbTkOou0eLLO5Xug6y5zZMU7zNMC+rUC7muxu69jzPno+V4IKbSu+OTJCis0ogBGQ8BsGwATBWQoHmJRECiPkbAzH0AAsseDPH1qKa0ACkFBp5nQFlRgAQwMKvgOzEsXLFq4NFl0UA9GUOMkGAoozBnFBlRQAxDEEWqLDE4yTPW9eN838yt1nACcwTd7UowCGQASkuIZQeFIrnTxy3KNDwACSIoYgH3a-Ay8Q94oABWujfdgHjiEkR8MnX514WvIirOsChIAQ4xYjSUqMsjDLeT0n1f+Ho5RoxMndegex+TEjLIAxagFgJVQytqVCFBrKeFslACgRgEbJSkkZBkSolIbRiAdHqQCDLLVWmdcaqCABk9CQRb0gDwV4tAAgACVVywlpOwDgsVnrQJgE9Ngn8YDf1pG6Bkr02DvV4LUEAPQJFwEQHeCAOBvq0gAPq7jwCAZYQA)

## What is a badge?

A badge is an element used to indicate the user that there is new information associated with any component in the app.

A badge is not an element used to indicate the user the existence of new features in the app. Another element should be used for that objective.

What is a new feature and new information in the app?

Let’s explain it with examples:

-   New feature: a new area in the app that displays new available plans.
    
-   New information: a new plan is included in that area.
    
-   New feature: a new area in the app that shows the latest mobile phone launches.
    
-   New information: a new mobile launch is included in that area.
    

The badge definition is split into 2 types of badge:

-   Non-numeric badge
    
-   Numeric badge
    

## Non-numeric Badge

### Definition

The non-numeric badge is an element displayed on any component of the app to indicate the user that there is new non-urgent and impersonal information associated with it.

The non-numeric badge is used for:

-   Non-urgent and impersonal use cases
    

To indicate the user that is new information available. The new available information is not personal. It is available for a group of users, not for each single user.

-   The non-numeric badge
    

Should not send push notifications or other communications to the users. Should not count in the app launcher badge.

### Behavior

New information is available

The non-numeric badge is displayed on the element that contains new information. If an element of the screen contains new information, the tab bar should also indicate the new information existence.

![](https://media.ffycdn.net/eu/telefonica/rVqgX8oGWADke2EX736q.png?width=1000&format=webp&quality=80)

Connection between the badge and the new information

The non-numeric badge should guide the user to the new information. If the new information is placed at inner navigation levels, the badge should guide the user until the final new information destination (like a breadcrumb).

## Numeric Badge

[ComponentsBreadcrumbs](/d/iSp7b1DkYygv/n-a#/components/breadcrumbs)

* * *

[ComponentsButtons](/d/iSp7b1DkYygv/n-a#/components/buttons)
