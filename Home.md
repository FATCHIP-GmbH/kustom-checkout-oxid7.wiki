# Installation and Configuration Guide


|   |   |
|----------------------------|------------------------------------------------------|
| Module version             | 1.2.0 – as of 17.12.2026                             | 
| Module name:               | Kustom Checkout for the OXID eShop 7                 | 
| Module category:           | Payment methods / Payments                           |
| Module provider:           | Kustom AB – Brahegatan 10 – 114 37 Stockholm, Sweden | 
| Development of the module: | Fatchip GmbH (Mail: support@fatchip.de)              | 
| Kustom Merchant Support:   | support@kustom.co                                    | 

## 1. Feature Overview
### 1.1 Function description

This module enables you to extend your OXID eShop with the payment methods provided by Kustom. The “Kustom Checkout” integrates the payment options “Klarna invoice”, “Klarna instalment”, direct debit and credit card payments via Visa or MasterCard into a radically simple checkout solution. Your customers only need to provide information they already have in mind.
This greatly simplifies the purchase process and can cause your conversion rate to skyrocket—especially on smartphones and tablets. After installing this module and then activating the Kustom Checkout, your customers will have the option to switch directly from the product detail page or from the mini-basket to the Kustom Checkout. There, customers can complete the purchase simply by entering their email address and postal code.

### 1.2 System requirements and notes

For use of the OXID 7 Kustom Checkout module the following system prerequisites are required:

* Installed and operational OXID eShop version 7.0 or higher
* Kustom merchant account
* PHP version from 8.0 up to 8.5
* Shop must run with an SSL certificate and the https-address must be stored in the shop-config
* For automatic payment-status updates the shop must be externally reachable
* The server on which the OXID 7 Kustom Checkout module for the OXID eShop is to be used must naturally meet the OXID server and system requirements: https://docs.oxid-esales.com/eshop/de/7.1/installation/neu-installation/server-und-systemvoraussetzungen.html


### 1.3 External accessibility of the shop

Kustom sends requests to your OXID eShop for transaction validation. 


To allow such callback calls from Kustom to your shop, your shop must be freely reachable from the internet. This means it must not have password protection, IP blocking or firewall protection in your shop that prevents Kustom from sending the corresponding information to the shop. 


Pay particular attention if you want to test in your development or staging environment: HTTPS calls from the external Kustom servers to port 443 of your server must be allowed. 


## 2. Installation

To install the OXID 7 Kustom Checkout module carry out the following steps:

* Log in to the command line (CLI) and navigate to the root directory of the shop.
* Execute the following command:
   ```
   composer require fatchip-gmbh/kustom-checkout-oxid7
   ```
* Then activate the module via _Extensions → Modules → “Kustom Checkout” → Overview_ and click **“Activate”**. 


## 3. Update

The current version number of the OXID 7 Kustom Checkout module can be found under the project’s GitHub releases:  https://github.com/FATCHIP-GmbH/kustom-checkout-oxid7/releases

You can also follow our LinkedIn account for plugin-updates: https://de.linkedin.com/company/fatchip


To update the Kustom Checkout module for OXID 7 perform the following steps:

* Log in via sFTP/FTP to your server and switch to the root directory of the shop. 
* Open the composer.json and change the specified version to the version to which you want to update. 
![composer.json changes for update](https://wiki.fatchip.de/_media/public/kustom_update.png?w=600&tok=674d52)
* Log in to the command line (CLI) and navigate to the root directory of the shop. 
* Execute:
   ```
   composer update
   ```
* Log into the Admin of your OXID eShop. 
* Call up the plugin under Extensions → Modules. 
* Deactivate the plugin and activate it again. 

## 4. Configuration of the module
### 4.1 Kustom menu

In the eShop Admin main menu a new section “Kustom” appears on the left with several submenu entries. 
![menue](https://wiki.fatchip.de/_media/public/kustom_menu_en.png)

### 4.2 General

For a detailed description of the various settings please refer to the tooltips [?] in the backend. 
![Configuration: General](https://wiki.fatchip.de/_media/public/kustom_general_en.png)
|   |   |
|---|---|
| Mode: | Choose between Playground (test operation) and Live (productive operation). Switch to productive only after successful integration tests and consultation with your Kustom Integration Manager. | 
| Merchant ID / API username: | Enter your Kustom Merchant ID here. You received this in the welcome email from Kustom. This Merchant ID and the password apply globally for all countries unless you have received different Merchant IDs for individual countries, in which case you can add country-specific credentials below. | 
| Password / API password: | Enter the password appropriate for the Merchant ID. You received this in the welcome email from Kustom. | 
| Add country specific credentials (optional): | If you have received separate credentials from Kustom for individual countries:| 
| country | Select the country for which you want to add credentials. | 
| Merchant ID / API username: | Enter the Merchant ID/API username for this country. |
| Password / API password: | Enter the corresponding password/API password for this country. |
| Enable logging: | Enable the logging function so that all API communication with Kustom is recorded in the MySQL table tcKustom_logs. This can be useful for analysis or error-fixing. In productive operation it should be switched off, because large log volumes may accumulate and sensitive data might be stored. | 
| Send additional product data to Kustom?| |
| Product URLs: | Send the URLs of the article detail pages of the products in your customers’ shopping baskets to Kustom so that Kustom can link to your articles in the Kustom Portal. | 
| Image URLs: | Send the URLs of the article images of the products in your customers’ shopping baskets to Kustom so that Kustom can display them in the Kustom Portal. | 
| Enable anonymization: | Enable anonymization to hide the actual product names in the shopping basket from Kustom. This is recommended for online pharmacies for example, but should only be done after consultation with your Kustom Integration Manager. | 
| In language: | With this option you can deposit a suitable anonymized product title for each shop language.  |
| Anonymized product title: | Enter the string that will be sent to Kustom instead of the actual product title. Note: article numbers are also anonymized so no deduction to the purchased articles is possible.|  
| Allowed customer types | Here you can set whether the shop accepts only B2C transactions (default), only B2B transactions or both B2C and B2B, and which customer type is given priority. In certain target countries this causes the Kustom Checkout IFrame to immediately display an optimized form for companies vs. individuals. Please note that B2B functions are only activated on request for individual countries.  Contact your Kustom Account Manager if you wish to offer B2B sales so that this can be activated. 
| Kustom Checkout Delivery Method: | Selection of the shipping method which should be used for Kustom Express Checkout. |
| Set terms and conditions URI - mandatory: | Enter the URL to your GTC here. | 
| URL for Cancellation rights - mandatory: | Enter the URL to your website page with explanation of the right of withdrawal. | 
| URL for Shipping details - mandatory: | Enter the URL to your shipping details. | 

### 4.3 Configuration

On this page you can configure the Kustom Checkout-specific settings. 

For a detailed description of the various settings please refer to the tooltips [?]. 

![Configuration: configuration](https://wiki.fatchip.de/_media/public/kustom_config_en.png)

|   |   |
|---|---|
| Default Shop Country: | Choose from the list the country for which the Kustom Checkout should be loaded by default until the customer has indicated his country. | 
| Allow separate shipping address: | If you want to allow delivery to a separate delivery address, enable this switch. | 
| Phone number mandatory: | If you require the phone number to be mandatory, activate this switch. Normally phone number is not mandatory for Kustom. Make sure this option is switched on if you have made the phone number a mandatory field under Admin → Master data → Basic settings → “Must” fields for customer registration. | 
| Date of birth mandatory: | If you require the date of birth to be mandatory, activate this switch. Normally date of birth is not mandatory for Kustom. However this information is necessary to enable purchase by invoice or instalment. Make sure this option is switched on if you have made the date of birth a mandatory field under Admin → Master data → Basic settings → “Must” fields for customer registration. | 
| Enable autofocus on Kustom Checkout iframe: | With the help of this switch you can make the Kustom IFrame automatically focused when the page with the Kustom Checkout loads. |
| Add custom checkbox to Kustom Checkout iframe |  IFrame: You have the option to enable an additional checkbox inside the Kustom Checkout IFrame to offer the customer a) creation of a customer account, b) newsletter sign-up, or both. If the customer already has a customer account or is already subscribed to the newsletter, the text of the checkbox is automatically adjusted or the checkbox may be completely hidden. |
| Do not show a Checkbox | activate or deactivate | 
| Create Customer Account | activate or deactivate  | 
| Subscribe to Newsletter | activate or deactivate  | 
| Create Customer Account AND subscribe to Newsletter | activate or deactivate  | 
| Order validation: |  | 
| No validation: |  You can enable an additional verification of the shopping cart, which upon submitting the Kustom Checkout order once again checks the availability of the desired items to avoid errors from overselling. It is recommended to use the mode “Successful validation required”. | 
| Perform validation, but ignore validation timeouts |  | 
| Require successful validation  |  | 
| Enable pre-filling: |  Enable automatic pre-filling of the Kustom Checkout IFrame with the data of the customer logged into the OXID eShop.  | 
| Enable pre-filling notice:  | If the automatic pre-filling of the Kustom Checkout IFrame is active, then for certain countries a corresponding data protection notice must be displayed. This notice is activated via this switch.  | 
| In Language: | For each shop language you can deposit corresponding URLs and texts. Select the appropriate language in the dropdown “In language”. |
| Set terms and conditions URI - mandatory | Enter the URL to your General Terms & Conditions that will be linked in the Kustom Checkout IFrame. The URL must start with https:. |
| URL for Cancellation rights - mandatory | : Enter the URL to your website with the explanation of the right of withdrawal. The URL must start with https:.  |
| URL for Shipping details - mandatory | : These shipping notes will be displayed to the customer on the “Thank you” page after order completion.  |


### 4.4 Design Settings
![Configuration: Design settings](https://wiki.fatchip.de/_media/public/kustom_design_en.png)

Here you can configure the design settings for use with the Kustom module for the OXID eShop. For a detailed description of the various settings please refer to the tooltips [?]. 

|   |   |
|---|---|
| Footer | Choose here whether the Kustom logo should be embedded in the footer of your shop. |
| Kustom Checkout Design Options | with these settings you can adapt the look & feel of the Kustom Checkout IFrame to your shop layout. Leave the fields blank to use the Kustom standard color scheme. | 
| Button: | Background color of the payment-button inside the Kustom Checkout IFrame | 
| Button Text: |  Color of the text of the payment button in the Kustom Checkout IFrame | 
| Checkbox: | Background color of the check-boxes inside the Kustom Checkout IFrame | 
| Checkbox Checkmark: | Color of the check-mark inside check-boxes in the Kustom Checkout IFrame| 
| Header: | Color of the headings/titles inside the Kustom Checkout IFrame| 
| Link: | Color of the links inside the Kustom Checkout IFrame | 
| Border Radius: | With this setting you can determine the degree of rounding of the border of the Kustom Checkout IFrame. Tip: Click one of the color fields to open a convenient color-picker so that the hexadecimal color code is automatically entered. The radius setting immediately affects the input field itself so you can see how the chosen radius will look in the frontend. | 

### 4.5 External Payment Methods
Within the Kustom Checkout iframe, you have the option to integrate additional external payment methods alongside the standard Kustom payment types.

![Configuration: External Payment Methods](https://wiki.fatchip.de/_media/public/kustom_extpay_en.png)

#### External Payment Methods
The Kustom Checkout and Kustom Payments module for the OXID eShop already includes implementations for the following external payment methods, which are part of the standard functionality of the OXID eShop:

* Cash on delivery
* Prepayment (advance payment)

This means, for example, if you activate "Cash on delivery" as an external payment method, your customers can start the Kustom Checkout in the shop frontend and select "Cash on delivery" directly as a payment option within the Kustom Checkout iframe. The advantage is that even in the case of a guest order with cash on delivery, the address data is automatically pre-filled if:

a) the customer's browser is recognized again by Kustom via cookie after a previous Kustom purchase was made with this browser — OR —

b) the customer is recognized by Kustom after entering their email address and postal code, having already made a Kustom purchase in the same or any other shop using these details.

Further external payment methods can be added via modules. See the chapter "Modules for External Payment Methods."

#### Modules for External Payment Methods
The following modules can be used together with the present Kustom Checkout and Kustom Payments module for the OXID eShop:
* Amazon Pay & Login 4 OXID by best it GmbH & Co. KG
* PayPal module by OXID eSales AG

Both modules provide functionality that allows you to activate Amazon Pay or PayPal as "External Payment Methods" in your online shop.

#### Custom External Payment Methods
Furthermore, developers have the option to add additional external payment methods to the predefined payment types at the module level. Please note that these may need to comply with agreements between you and Kustom. The integrations included in the scope of the present Kustom Checkout and Kustom Payments module for the OXID eShop for Prepayment, Cash on Delivery, Amazon Pay, and PayPal can serve as templates.
Extend the Controllers/KustomOrderController.php and add the corresponding actions for your new payment methods in the method KustomExternalPayment(). Also, add the name of your new payment method by extending Core/KustomConsts.php in the method getKustomExternalPaymentNames(). Only names approved by Kustom may be used. If interested, please contact your Kustom Integration Manager.

#### Settings for External Payment Methods
Under the menu item "External Payment Methods," all payment types that you have set up and activated in the Shop Settings → Payment Methods section will be listed. For each payment type, you can now make the following settings:

|   |   |
|---|---|
| Payment Method | Assign this external payment method to one of the predefined payment types. Additional payment types can be added by developers in this list; see chapter: "Adding Custom External Payment Methods." |
| External Payment Method |Use this toggle to activate this payment method as an external payment method for Kustom Checkout. If active, the customer can select this payment method from the list in the Kustom Checkout iframe.|
|In Language: | Store corresponding image URIs for each shop language. Select the respective language from the drop-down "In Language." |
|Image URI external payment method |Enter the URL of an image to be displayed next to the payment method in the Kustom Checkout iframe. Ideally, use an image from a secure URL starting with https. Image size: 69×24 pixels.|

Images for external payment methods are displayed here in the Kustom Checkout iframe:
![Configuration: External Payment Method icons](https://wiki.fatchip.de/_media/public/kustom_extpayicon_en.png)


### 4.6 External Merchant Methods

Enable the functions on this page only if you have been instructed accordingly by your Kustom Integration Manager. 

“Kustom Extra Merchant Data” refers to additional information about your customers which may be automatically transmitted by your shop to Kustom for better risk assessment. 

![Configuration: External Merchant Methods ](https://wiki.fatchip.de/_media/public/kustom_extmerch_en.png)

With “Customer Account Info” information about the customer account is transmitted to Kustom: when the account was created, when it was last changed. 


The “Payment History Full” transmits information about the number and sums of a customer’s purchases, the date of first and last purchases as well as the payment method used. If you transmit this information to Kustom, please assign for each payment method in the shop once which type of payment it is and whether and how such orders are reported as paid to Kustom. 


#### Metadata

Using the pass-through field “merchant_data” you can if needed transmit individual additional information for an order to Kustom. You can later access these data via the API when you retrieve the order data from Kustom. You can transmit here for example a simple string but also a complex JSON structure as a string to Kustom. 


If the corresponding switch is set in the admin backend, the method getPassThroughField() of the class KustomPassThrough is executed. This class returns an empty response by default. To transmit individual information to Kustom you need to override this class using your own module. 


This is the simplest way to transmit additional information to Kustom. More details can be found in the developer documentation. 


Here is an example for an individual extension module:
```
class your_module_pass_through extends your_module_pass_through_parent
{
    public function getPassThroughField()
    {
        $mainData = "any custom string";
        return $mainData;
    }
}
```

Your module must be registered in your shop via Metadata.php. 


#### Further Attachments

Another, somewhat more complex way to transmit additional information to Kustom is to extend the Kustom module with an individual module so that further information packages such as Travel, Event, Voucher or Subscription are transmitted to Kustom. 


Here is an example for an individual extension module:
```
class your_module_Kustom_emd extends your_module_Kustom_emd_parent
{
    public function getAttachments($oxUser)
    {
        $mainData = parent::getAttachments($oxUser);
        $myEMDData = array(
            'your_custom_info' => array(
                'example_field' => 'example data'
            )
        );
        return array_merge($mainData, $myEMDData);
    }
}
```

Your module must be registered via Metadata.php in your shop. 


### 4.7 Shipping Methods

Under the menu item “Shipping Methods” in the Kustom menu section you will find the assignment of shipping methods to the shipping methods defined by Kustom for the Kustom Checkout. 

![Configuration: Shipping Methods ](https://wiki.fatchip.de/_media/public/kustom_shipping_en.png)

Here you inform Kustom that for example a shipping method “Pick-up” previously defined in OXID corresponds to the Kustom method “PickUpStore”. This mapping of the shipping methods created in OXID to the usual Kustom designations is entered once here for all shipping methods. 


The assignment of the shipping methods is optional. You can also leave the selection empty. However, an accurate assignment makes risk assessment by Kustom easier and helps customer service in the event of questions about an order. 


If you support delivery to a DHL Packstation, an assignment is required as described in the next point:

#### DHL Packstation

The shipping-methods assignment is also used to determine which DHL shipping methods allow delivery to DHL Packstations. If you do not wish to offer Packstation deliveries, choose “Postal”. If you do wish to deliver to Packstations, choose “Postal + DHLPackstation”. 

### 4.8 On-Site Messaging

Under the **"On-Site Messaging"** menu item, you can configure which of the shipping and payment methods available in the Kustom Checkout should be displayed using the Kustom On-Site Elements.

![image](https://wiki.fatchip.de/_media/public/kustom-on-site-messaging_en.png)

To configure this feature, log in to the Kustom Portal and register your domain at [https://portal.kustom.co/apps/elements](https://portal.kustom.co/apps/elements "https://portal.kustom.co/apps/elements").

Then copy the installation script and paste it into the **Complete Elements Script from the Portal** field in the OXID Admin.

![image](https://wiki.fatchip.de/_media/public/kustom-elements.png)

In the **"On-Site Messaging"** admin section, you can also configure which payment and shipping methods should be included or excluded, as well as specify where the On-Site Messages should be displayed in your shop.

Simply toggle the following four options on or off:

- Payment display on product pages
- Payment display on the basket page
- Delivery display on product pages
- Delivery display on the basket page

### 4.9 Express Checkout

Under the **"Express Checkout"** menu item, you can configure the Kustom Shipping Assistant (TMS) integration and control where Express Checkout buttons are displayed in your shop.

![image](https://wiki.fatchip.de/_media/public/kustom-express-checkout_en.png)

#### Kustom Shipping Assistant (TMS)

To use the Kustom Shipping Assistant, first create the access credentials in the shop administration:

| **Setting** | **Description** |
| :--- | :--- |
| TMS URL | URL of the TMS endpoint to be copied. |
| TMS identifier | Define your access credentials for the TMS endpoint here. |
| TMS key | Define your access credentials for the TMS endpoint here. |

Next, configure your shop as a TMS provider in the Kustom Portal at [https://portal.kustom.co/apps/shipping](https://portal.kustom.co/apps/shipping "https://portal.kustom.co/apps/shipping").

1. Click on "Add New" and then select "Create TMS". Enter any name and paste the TMS URL provided in the OXID administration.
2. Create a profile with any name. Select the TMS you just created and enter the identifier and key you defined in the OXID administration. Also, enable the option "Naming is controlled by TMS".
3. Enable the country "Global" for the profile.

#### Express Checkout Buttons

To integrate the Express Checkout buttons into your shop, you must first register your shop domain in the [Kustom Portal](https://portal.playground.kustom.co/apps/elements).

Then copy the complete Elements script from the portal and enter it in your shop administration.

| Setting | Description |
|---|---|
| Complete Portal Elements script | Enter the complete Elements script provided by the Kustom Portal. |
| Express checkout button on product pages | Enables the display of the Express Checkout button on product detail pages. |
| Express checkout button on the basket page | Enables the display of the Express Checkout button on the shopping cart page. |
| Express checkout button in the mini basket | Enables the display of the Express Checkout button in the mini cart. |

### 5. Activation of the Kustom Checkout
#### 5.1 Maintain credentials

To activate the Kustom Checkout, you must enter your Merchant ID or API-username and the corresponding password under the menu item _Kustom → General_. 


#### 5.2 Maintain legal notices

The following fields must (per selectable language) be filled under menu item Kustom → General and under Kustom → Configuration: 
* Set terms and conditions URI - mandatory
* URL for Cancellation rights - mandatory
* URL for Shipping details - mandatory


#### 5.3 Technical prerequisite for activation

For correct activation of the Kustom Checkout the variables $this->sSSLShopURL and $this->sAdminSSLURL must be configured in the file config.inc.php. 

```
$this->sShopURL     = 'https://YOUR-SHOP.URL';     // eShop base url, required
$this->sSSLShopURL  = 'https://YOUR-SHOP.URL';     // eShop SSL url, required for Kustom-Checkout
$this->sAdminSSLURL = 'https://YOUR-SHOP.URL/admin'; // eShop Admin SSL url, required for Kustom-Checkout
```

Log in to the command line (CLI), navigate to the shop’s root directory /source and edit config.inc.php. 


#### 5.4 Maintain the payment method

Then navigate to _Shop settings → Payment methods_ and activate the payment method **“Kustom Checkout”** and maintain the country-assignment for the Kustom Checkout under the _“Countries”_ tab. 


#### 5.5 Maintain shipping methods

Ensure that the payment method **“Kustom Checkout”** is assigned in your shipping methods under _Shop settings → Shipping methods → Select shipping method → Tab Payment_. 


