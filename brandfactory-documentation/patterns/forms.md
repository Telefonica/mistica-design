---
title: "Forms"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/patterns/forms
---

# Forms

## Good practices

A form is a conversation. And just like all conversations, this needs to be structured in a logical way, between two parties: in this case, between the user and our app. With the aim of building forms that facilitate coherent communication through our product, making this process as easy as possible for users, we've compiled several tips that can help us improve usability.

Request only the necessary information: We recommend deleting the fields whose information can be: collected in another way; collected later; or simply deleted. Remember that short forms increase the conversion ratio.

Use Title1 to group together related fields, helping to provide more context and facilitate interface scanning.

Follow a logical and predictable order: For example, we'll first request the credit card number, followed by the expiration date and lastly, the CVV number.

## Structure

When a user accesses a form, we must, insofar as possible, avoid showing a large number of fields that require filling out, since this can frustrate the user when completing the form.

While it may be difficult to ascertain whether or not a form is very long, the type of flow or context can help us when structuring the different steps. We at Telefónica CX recommend designing forms with a maximum of 3 fields per step, as long as these fields are of the same type.

#### Multi-step forms

This technique can be used to distribute form fields across more than one screen, incorporating the use of a progress bar or a stepper to ensure that users are aware of their status at all times. When using this feature, each screen should show groupings of fields that are of the same type e.g. city, state and post code.

#### Layout of form elements

To organize the fields within a form, we have a modular layout that allows us to modify their distribution in accordance with our requirements. The layout can assume the form of a single column, which will be the default option, that stacks the fields vertically; two columns, allowing us to horizontally group related fields; or a combination of both layouts throughout the form.

There is a component called "DoubleField" to make this possible in a easy way.

**One-column layout**

This layout allows us to stack the fields vertically, which makes it easier for users to scan through and complete a form.

**Two-column layout**

If we need to distribute multiple fields in the same row, we'll use this two-column layout. We'll restrict its use for related fields, which require the user to enter a little bit of information. Remember that the fields in the two-column format are not as wide as those in the one-column format; as such, they serve as reference or visual orientation for the user in fields where 1 to 4 characters must be entered.

We can combine the one-column and two-column layouts throughout the form. The fields for entering a payment method are a clear example of the combination of full-width fields immediately followed by two side-by-side fields in the two-column format.

[Embedded content](https://mistica-web.vercel.app/playroom/preview/#?code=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)

## Behavior

#### Auto-focus

When a user enters a form, it will not auto-focus on any of the fields.

#### Auto-jump

Auto-jump is the feature that allows the user to jump to the next field after filling out the information required by an input field.

This behavior only applies to fields that have a character restriction for a specific format. For example, a credit card number, a telephone number, a date, a selector, a post code, etc.

The auto-jump feature always moves forwards. In other words, if the first field is not filled in and the user goes directly to the second field, there would be an auto-jump to the third field, but never an auto-jump from the second to the first, nor from the third to the first.

**Behavior in case of error**

If there is format error, auto-jump does not occur. Instead, the error message would appear.

**Behavior in the last field with auto-jump**

We have two scenarios

1. When the last field has auto-jump and there are no other fields that precede it. In this case, the keyboard will collapse and disappear.
2. When the last field has auto-jump and there are other fields that precede it. In this case, the focus would jump to the next enabled field. From this point on, the user will need to manually jump to the next field, or close the keyboard.

#### Scroll

To provide the user with the full context of the form or the process to be started, and so that they don't have problems viewing it on a screen with a conversational header and keyboard that can be positioned above the lower fields (reducing the focus of the screen), we will set a behavior for the scroll based on the 3 following states:

**State 0**

When entering a form, there will be no auto-focus on the first field. Rather, the user will need to proactively tap on the first field, or any other field.

**State 1**

When the user taps on one of the fields, the scroll positions the selected field when the header is hidden away, allowing users to view more information.

**State 2**

If there is no more content at the bottom of the screen, the scroll will remain static when the user focuses on the remaining fields. If we had a very long form, the scroll would continue to move down, allowing the user to see the following information at all times.

## Errors

Forms have a specific format to give users feedback on their completion and possible errors.

Errors are always specific to the input they refer to, telling users with as much as precision as possible the information they need to complete it successfully. Please use concise but helpful copywriting for these messages and avoid being vague or too general.

In the specific case of the date field with limited date range, the error should be always shown when the user select a non valid/permitted range.

Also take into account that form errors related with login are an exception to this rule. They shouldn’t point out a specific form element to avoid any possible unauthorized access. Show these errors with a general message in an alert instead.

These error messages are persistent until users retry submitting the form.

We at Mística do not recommend abusing the 'disabled' statuses, as users are often unable to properly interpret this type of status.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

#### Errors in terms & conditions checkboxes in forms

Error in forms with Terms & Condition checkboxes always shows alert/dialog component when user doesn't mark this checkbox.

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

## Actions in forms

Actions allow users to submit a completed form.

**Positioning of the buttons on forms**

The buttons shall remain fixed to the bottom of the screen. When the keyboard is displayed, it will appear over the buttons.

**Keyboard actions**

To facilitate navigation through a form, users can use the actions that are available in the keyboard toolbar.

**Alphanumeric, numeric and picker keyboards**

In a form, the lower right part of alphanumeric, numeric and picker keyboards have a function that allows the user to move to the next field (Next), before marking the action as completed (Done) once they have reached the final field. Once the user has tapped Done, the keyboard will disappear. Then, it will be the action of the CTA that allows the process to continue.

By tapping anywhere on the screen (as long as it is not an input field), the keyboard will disappear.

Related content

[Find more information about buttons](https://brandfactory.telefonica.com/r/k1-ja-6aqkJEyIXya8LxFVsTr_BAKRz2VKloGMmrxMs)

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Implementation

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)

### Additional info

**Embed**

![](https://brandfactory.telefonica.com/api/file-icon/file-.svg?mod=v1/contain=640x640)
