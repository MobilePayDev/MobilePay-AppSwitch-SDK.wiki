### iPhone

The AppSwitch SDK supports three countries, which corresponds to respective versions of the MobilePay app, and each app has a distinct url scheme:  

MobilePay Denmark: **mobilepay://**  

MobilePay Norway:  **mobilepayno://**  

MobilePay Finland: **mobilepayfi://**  



####1. Enable AppSwitch
Open your info.plist find "URL types" entry and add a "URL Identifier" entry with a value matching your bundle identifier fx. "com.trifork.MobilePayFruitShop".

Then add a "URL Schemes" Item with a name matching your app. In this example we use "fruitshop", and you should not add this to your production app - this is just an example! This is the part that enables opening your app from an url.
 
![add urlscheme to info.plist](https://github.com/MobilePayDev/MobilePay-AppSwitch-SDK/blob/master/doc/wiki/images/ios/xcode_add_url_scheme_to_info_plist.png)

In this case you are now able to open a browser on your iPhone and type in "fruitshop://" and your app will open.

As of Xcode 7 and iOS9 SDK you must also whitelist the MobilePay URL scheme for the SDK (your merchant app) in order for it to be able to open the MobilePay app.
This must be added to your info.plist - see the below screenshot.
![whitelist urlscheme in info.plist](https://github.com/MobilePayDev/MobilePay-AppSwitch-SDK/blob/master/doc/wiki/images/ios/xcode_whitelist_urlschemes.png)



####2. Add the SDK to your project
You can add the AppSwitch SDK either via CocoaPods or manually

**CocoaPods**

Close Xcode

Create a Podfile with the following: 
```objective-c
platform :ios, '7.0'

target 'Fruitshop' do
pod 'MobilePay-AppSwitch-SDK'
end
```
Run a 'pod install' in the folder where your Podfile is located.

Open your projects workspace file - f.ex fruitshop.xcworkspace. Don't open your project with *.xcodeproj after adding CocoaPods

Or read the tutorials on CocoaPods website - [CocoaPods.org](https://guides.cocoapods.org/)


**Manually**


The SDK is a static lib libMobilePayManager.a with a matching header file MobilePayManager.h.

Add the lib to your target under "Build Phases" -> "Link Binary Libraries With Libraries"

![link sdk with your project](https://github.com/MobilePayDev/MobilePay-AppSwitch-SDK/blob/master/doc/wiki/images/ios/xcode_link_sdk_with_project.png)

Add MobilePayManager.h to your project

![add header file](https://github.com/MobilePayDev/MobilePay-AppSwitch-SDK/blob/master/doc/wiki/images/ios/xcode_add_headers.png)

Open AppDelegate.m and setup the MobilePayManager
```objective-c
import "MobilePayManager.h"

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    /*
     * INFO!!! See the example app for more details on how to use the SDK.
     */
    [[MobilePayManager sharedInstance] setupWithMerchantId:@"APPDK0000000000" merchantUrlScheme:@"fruitshop" country:MobilePayCountry_Denmark];
    return YES;
}
```
<i>Replace "APPDK0000000000" and "fruitshop" in the example above with the MerchantId you have received from Danske Bank, and the URLScheme you have defined in your app. This example is based on integrating with the Danish version of the MobilePay app.</i>

If your project is able to build in Xcode without errors, you are ready to go.

Please note: It is NOT a requirement that you initialize the SDK in the appdelegate. Most likely you will do this when a certain viewcontroller related to payment is loaded. But this is a design decision you have to make! 


####3. Create your first payment

To start the payment flow you call the following method
```objective-c
    MobilePayPayment *payment = [[MobilePayPayment alloc]initWithOrderId:@"123456" productPrice:product.price];
    //No need to start a payment if one or more parameters are missing
    if (payment && (payment.orderId.length > 0) && (payment.productPrice >= 0)) {
        
        [[MobilePayManager sharedInstance]beginMobilePaymentWithPayment:payment error:^(NSError * _Nonnull error) {
            
            UIAlertView *alert = [[UIAlertView alloc] initWithTitle:error.localizedDescription
                                                            message:[NSString stringWithFormat:@"reason: %@, suggestion: %@",error.localizedFailureReason, error.localizedRecoverySuggestion]
                                                           delegate:self
                                                  cancelButtonTitle:@"Cancel"
                                                  otherButtonTitles:@"Install MobilePay",nil];
            [alert show];
            
        }];
        
    }
```
OrderId is sent through the payment flow and returned when payment is completed so that you are able to track the payment and deliver the right product.

An error will occur if MobilePay isn't installed, else the payment flow will start. 

Documentation for all parameters can be found in MobilePayManager.h 


####4. Handle callbacks from MobilePay
All communication back to your app is done through url communication and can be handled in a single method.

Open AppDelegate.m and add the following code
```objective-c
-(BOOL)application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options
{
    //IMPORTANT - YOU MUST USE THIS IF YOU COMPILING YOUR AGAINST IOS9 SDK
    [self handleMobilePayPaymentWithUrl:url];
    return YES;
}

- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
    //IMPORTANT - THIS IS DEPRECATED IN IOS9 - USE 'application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options' INSTEAD
    [self handleMobilePayPaymentWithUrl:url];
    return YES;
}

-(BOOL)application:(UIApplication *)application handleOpenURL:(NSURL *)url {
 
    //IMPORTANT - THIS IS DEPRECATED IN IOS9 - USE 'application:(UIApplication *)app openURL:(NSURL *)url options:(NSDictionary<NSString *,id> *)options' INSTEAD
    [self handleMobilePayPaymentWithUrl:url];
    return YES;
}

- (void)handleMobilePayPaymentWithUrl:(NSURL *)url
{
    [[MobilePayManager sharedInstance]handleMobilePayPaymentWithUrl:url success:^(MobilePaySuccessfulPayment * _Nullable mobilePaySuccessfulPayment) {
        NSString *orderId = mobilePaySuccessfulPayment.orderId;
        NSString *transactionId = mobilePaySuccessfulPayment.transactionId;
        NSString *amountWithdrawnFromCard = [NSString stringWithFormat:@"%f",mobilePaySuccessfulPayment.amountWithdrawnFromCard];
        NSLog(@"MobilePay purchase succeeded: Your have now paid for order with id '%@' and MobilePay transaction id '%@' and the amount withdrawn from the card is: '%@'", orderId, transactionId,amountWithdrawnFromCard);
        [ViewHelper showAlertWithTitle:@"MobilePay Succeeded" message:[NSString stringWithFormat:@"You have now paid with MobilePay. Your MobilePay transactionId is '%@'", transactionId]];
        
    } error:^(NSError * _Nonnull error) {
        NSDictionary *dict = error.userInfo;
        NSString *errorMessage = [dict valueForKey:NSLocalizedFailureReasonErrorKey];
        NSLog(@"MobilePay purchase failed:  Error code '%li' and message '%@'",(long)error.code,errorMessage);
        [ViewHelper showAlertWithTitle:[NSString stringWithFormat:@"MobilePay Error %li",(long)error.code] message:errorMessage];
        
        //TODO: show an appropriate error message to the user. Check MobilePayManager.h for a complete description of the error codes
        
        //An example of using the MobilePayErrorCode enum
        //if (error.code == MobilePayErrorCodeUpdateApp) {
        //    NSLog(@"You must update your MobilePay app");
        //}
    } cancel:^(MobilePayCancelledPayment * _Nullable mobilePayCancelledPayment) {
        NSLog(@"MobilePay purchase with order id '%@' cancelled by user", mobilePayCancelledPayment.orderId);
        [ViewHelper showAlertWithTitle:@"MobilePay Canceled" message:@"You cancelled the payment flow from MobilePay, please pick a fruit and try again"];
        
    }];
}

```
You have now implemented a full MobilePay payment flow, congrats!


***
***


###Examples of customizing different properties/settings of the SDK
See the MobilePayManager.h file for the defaults of each property

    
####IsMobilePayInstalled
This is the ONLY method that can called before the setupWithMerchantId:, and it checks if AppStore version of MobilePay is installed on the device.  

Currently there is a version of the MobilePay app in three countries, and therefore three URL schemes:  

Denmark: mobilepay://  

Norway: mobilepayno://  

Finland: mobilepayfi://  

```objective-c 
if ([[MobilePayManager sharedInstance]isMobilePayInstalled:MobilePayCountry_Denmark]) {
     [[MobilePayManager sharedInstance] setupWithMerchantId:@"APPDK0000000000" merchantUrlScheme:@"fruitshop" timeoutSeconds:60 returnSeconds:3 captureType:MobilePayCaptureType_Capture country:MobilePayCountry_Denmark];
}
```
    
####Reserve/Capture/Partial Capture
Capture: Money is withdrawn immediately.  

Reserve: A reservation of the amount is made.  

Partial Reservation: A approximated amount is reserved. And a amount smaller than the reserved amount is withdrawn.  

Default is Capture.  


```objective-c
[MobilePayManager sharedInstance].captureType = MobilePayCaptureType_Reserve ;
```
####TimeoutSeconds
A time limit you set for which the user must have swiped in MobilePay to confirm the purchase. If exceeded errorcode 8 is returned. Default is 0 = never timeout.  

This is just an example, but our recommendation is to set it set it high in case the user is on a edge / poor  connection.  

```objective-c
[[MobilePayManager sharedInstance]setTimeoutSeconds:90];
```
   
####ReturnSeconds
Seconds spend on the MobilePay receipt screen before returning to the merchant app - Default is 1 second.  

This is just an example, but our recommendation is to set Return Seconds low.  

```objective-c
[[MobilePayManager sharedInstance]setReturnSeconds:2];
```
####ServerCall Callback URL 
Set the optional Server Callback URL for server-to-server communication in order to receive instant feedback on current transaction. This enables merchants to react accordingly.  

Max 255 characters and it must be an HTTPS:// endpoint

```objective-c
[[MobilePayManager sharedInstance] setServerCallbackUrl:@"https://example.com/appswitchstatus"];
```

Upon completion the status of the payment will be posted to the callback URL (using http POST).
Here's an example of the posted variables:
```
TimeStamp:2016-11-30T12:42:02.536
OrderId:2016-11-30 Duy 3
MerchantId:APPDK8474110008
TransactionId:1556046783
Amount:00000001
Currency:DKK
Country:DK
PaymentStatus:RES
ReturnCode:00
ReasonCode:00
```

For the value of ReturnCode and ReasonCode, please refer to this page:
https://github.com/MobilePayDev/MobilePay-AppSwitch-API/tree/master/SOAP%20APIs/GetStatus 

