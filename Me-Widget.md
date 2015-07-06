## Examples

#### Me Drop-down List 
![](images/me-yale-open.png)

#### Me Settings Popup
![](images/me-yale-settings.png)

## Prerequisites
Before proceeding make sure to follow the setup steps in **[[Getting Started]]**.

## Usage
To use the Me Widget, copy and paste the following code into the HTML of your site.

```html
<div data-fc-me="OPTIONS"></div>
```

For example this snippet sets all available options.
```html
<div data-fc-me="library:true;password:true;billing:true;shipping:true;loginLabel:My Account;history:true;optInMail:true;optInLabel:I would like to receive new book announcements and exclusive discounts. Sign me up."></div>
```

## Options
|Option|Valid Values|Default Value|Description|
|------|------------|-------------|-----------|
|**library**|_true_ or _false_|_false_|If _true_, displays the Library link in the Drop-down List.|
|**password**|_true_ or _false_|_false_|If _true_, allows user to change password in the Settings Popup.|
|**billing**|_true_ or false|false|If _true_, allows user to change Billing address in the Settings Popup.|
|**shipping**|_true_ of _false_|false|If _true_, allows user to change Shipping address in the Settings Popup.|
|**loginLabel**|text string|_Sign In_|The text shown if the user is not logged in.|
|**history**|_true_ or _false_|_false_|If _true_, displays the Order History link in the Drop-down List.| 
|**optInMail**|_true_ of _false_|_false_|If _true_, include the Opt-In-Mail check-box on the Settings Popup.|
|**optInLabel**|text string|NO DEFAULT|The text shown for the Opt-In-Mail check-box on the Settings Popup.|