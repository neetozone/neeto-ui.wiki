neetoUI and a11y audit. 

# neetoUI and a11y audit

# Overlays

### 1. Modals & Alerts

![Group_1_(3)](https://user-images.githubusercontent.com/48869249/155074498-0becdb0b-eed4-4974-84ea-ea6a7d2e3a5a.png)

**Header bottom spacing**

In the example shown above, we are using the same bottom spacing for both the Modals. But for the second Modal the spacing seems a bit odd. 

***Possible Solution***

<img width="673" alt="Screenshot_2022-02-22_at_11 38 25_AM" src="https://user-images.githubusercontent.com/48869249/155074575-d0c2f3fc-8a4d-4cc3-854d-14227f4c80a7.png">

***Benefits***

- Here the Modal Close icon is aligned with the Header text, so we can provide a compact look for Modals.
- Modal Header bottom spacing works well for both cases (description and form components).
- In Pane, we already have this alignment. In terms of consistency, it would be better if we could follow the same approach in Modal/Alert.

**Modal Close Button**

`28x28px` icon-only button

**Modal Footer Buttons**

Submit - [primary - large Button](https://neetoui.netlify.app/?path=/story/components-button--primary&args=size:large)

Cancel - [text - large Button](https://neetoui.netlify.app/?path=/story/components-button--primary&args=style:text;size:large)

**Modal Footer Buttons spacing**

`8px`

**Loading state**

Modal

Currently, we are providing a boolean `loading` prop, but we are using an empty UI state for this.

Alert

PageLoader

### 2. Pane

**Pane Close Button**

`28x28px` icon-only button

**Pane Footer Buttons**

Submit - [primary - large Button](https://neetoui.netlify.app/?path=/story/components-button--primary&args=size:large)

Cancel - [text - large Button](https://neetoui.netlify.app/?path=/story/components-button--primary&args=style:text;size:large)

**Pane Footer Buttons spacing**

`8px`

**Loading state**

Currently, we are providing a boolean `loading` prop, but we are using an empty UI state for this.