---
title: "Spinner"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/components/spinner
---

# Spinner

# Spinner

Provide feedback to the user about their request being processed.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIyALCPFEgQwBcAzCNAWwGUYSYwzDhQD0APgA6AOyRRsmaRSrMAnvwC8wYIqUUARozABrAOZoIAVylR4FSCQ5kAdAeNnL1gDQ6lejrDQAGRhWZlsJEABGAAcADypSbCgI7yldfX8YNABhUg5be0cnORwA1J8KaIgybGZsCClwkFZsWJhkkFT0tGwTajCKAAYu3Twk5momgCZBqbiUiuoYXv6myMHBzGoFtIoAXz3pSV2kACEIeOjGKDkpEwANTUiANj3K69uTAE0n1+P0pDcZiGIxUK5gGCaADMUz2-3SFEBwOMYMMkOALzhFQBvH4gmxCNYFhIJAA6uNtrsEbopIxOJCIqw0BZamQIgT0kw9Hx1BEAGqMHqMKTMCiWZg1WDsqnUiiYRgkCzokwwZhAlgwAAUEXlQpFAHkLBKkjAUhQIrBWIxicwIgBKQ4y6kNbLUYUqgWK9Ga+Veu0UdRiKiq9XMLU6wXYYXMQ3GqWdOUKpUOjm6CDROoNMiaADaqfSwETXqalutJFtCbDsQGEQAIiEyxX9iNZbpC76lU09GhhR1PBQqzWQKce9YIs3822i53zSAFWG0LS6phTZWYNWmgBBctZJfyVcTp2y9tJmBNKQwEwsfdmwdNAByl+vK-HexbrYoJ+Ls-pckYt-XIcAFl2ijV932pABdR1W3EAkkBEdVjHhJQEKQox4QQ85YmOBCSlwkodDIVQNC0CpXFMcwrBsChNU1f1A0-AkyDGZgwGoWiVTVYEw21EBdSjA0jUlVc7X9bQjyUMBGDIGBZ1LG0IngScMGYCxFzsPI0GcCj3GogBuVNpNk2du17JSVNVdS0kKbSXBBPTrBHXtDMkuwZLkiJ513Z9V2UtylFU6zNIcOzdKo6xtwXPcV1c1tjM8kALyvZc-MstSNNsnSHIiqBHxS-c4tlBKf1A-8EHS4KInUkhNX6ZhojIeARBEaJsDAMgLE4JxoloIQyBEdYpgAFkG2Zhv9ABWQYAFIKGmuapAgABaDBohgFgIiK9IYN0PY7Xo98lhWIdpJIMBNXWTYOOW+aAE44jtHZ0jGKAJiaM6LquubbpmOZYiezoKjkMhoiYFQmlYfhYme3QFV6KQAEkw04JrZwhEUslhpQACsLGI7BWBUXJMZFD6YExtBYYOI4dCQRGpBIbAL1RCFeTnXKIhQxECCWekBT1UUBOjTQuNDcN+MjaNYxE+0sSPQE2qkC80FEbmEN5mB+alkVMJEBmmYvXCRHw6ROhACYtbgRAgIgHBiMFAB9R88BAPYgA)

## Usage

It is always preferred to show an error in the same page. This way, users can easily retry the action or edit something if they have to. In these cases, if the action to submit provokes a loading time, it should be indicated in the submit button with a spinner. You can see how to apply spinner in buttons [here](/r/k1-ja-6aqkJEyIXya8LxFVsTr_BAKRz2VKloGMmrxMs).

Consider using the spinner with or without a title depending on the expected load time. If the expected load time is high enough (500 ms and on) for users to be able to read it, you should include a title with the spinner. This is critical for very high expected load times (3s and on), where you should inform users of the expected load time with as much precision as possible (for instance, use “a minute” instead of “a while”).

Use a spinner when:  

-   The content to be loaded is unknown (e.g. third-party webviews).
    
-   There is a partial load triggered by user request.
    

Don't use a spinner when:

-   It is the initial content load. Use a skeleton instead.
    
-   The load is not triggered by user action. Use a [loading bar](/r/TSfY0stRxSYRauyKtixmzxs3hPago8C7926INDv3Gnc) instead.
    

## Accessibility

#### Accessibility label

By default, the spinner is read by screen readers with the text "Loading" (translated into each supported language).

If you don’t want the spinner to be read by a screen reader, it can be deactivated. However, even if deactivated and the screen reader doesn’t announce "loading," the tooltip will still appear when hovering the mouse over it.

Example

-   Default behavior: When the spinner is visible, screen readers will announce "Loading."
    
-   Deactivation: Screen reader will not read the spinner, but hovering will still show the tooltip for added context.
    

[ComponentsSnackbar](/d/iSp7b1DkYygv/n-a#/components/snackbar)

* * *

[ComponentsStacking group](/d/iSp7b1DkYygv/n-a#/components/stacking-group)
