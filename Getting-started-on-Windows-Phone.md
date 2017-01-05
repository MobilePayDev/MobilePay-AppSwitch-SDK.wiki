## Windows Phone
* [Window Phone 8.0/8.1 (Silverlight)](#window-phone-8081-silverlight)
* [Window Phone 8.1 (Windows Runtime)](#window-phone-81-windows-runtime)
* [Window 10 (Mobile)](#window-10-mobile)

### Window Phone 8.0/8.1 (Silverlight)
In this example we use "fruitshop", and you should not add this to your production app - this is just an example! 

####1. Add the SDK to your project
Install the NuGet ["MobilePay.SDK"](https://www.nuget.org/packages/MobilePay.SDK/).

####2. Enable appswitch
Add an file association to with the fileType ".fruitshop" and protocol "fruitshop" in the "WMAppManifest.xml" file.  The following xml is added inside the &lt;App&gt; tag.
```xml
    <Extensions>
      <FileTypeAssociation Name="Fruitshop file type" NavUriFragment="fileToken=%s" TaskID="_default">
        <Logos>
          <Logo Size="small" IsRelative="true">Assets/small-33x33.png</Logo>
          <Logo Size="medium" IsRelative="true">Assets/medium-69x69.png</Logo>
          <Logo Size="large" IsRelative="true">Assets/large-176x176.png</Logo>
        </Logos>
        <SupportedFileTypes>
          <FileType ContentType="application/json">.fruitshop</FileType>
        </SupportedFileTypes>
      </FileTypeAssociation>
      <Protocol Name="fruitshop" NavUriFragment="encodedLaunchUri=%s" TaskID="_default" />
    </Extensions>
```
The file association is used to open the success result from MobilePay, that contains the signature. The protocol is used in the case of failure.

For version 1.0.x of the SDK the activation policy has to be set to Resume for the DefaultTask in the "WMAppManifest.xml" file.
```xml
<Tasks>
     <DefaultTask Name="_default" NavigationPage="Views/MainPage.xaml" ActivationPolicy="Resume" />
</Tasks>
```

####3. Create your first payment
Create an instance of MobilePayService
```C#
IMobilePayService mobilePayService = new MobilePayService("APPDK0000000000", Country.Denmark, "fruitshop", "fruitshop:failure");
```
Replace "APPDK0000000000" with your MerchantId, and use set the Country to the target country. 

To start the payment, then you first create an Uri from a Payment object with "CreatePaymentLaunchUri" method in mobilePayService.
```C#
var payment = new Payment
{
    OrderId = "1",
    ProductPrice = 0.01m,
    InstantCapture = true //If InstantCapture is set to false, this will make a reservation of the money, instead of a instant capture/withdraw
};
var uri = mobilePayService.CreatePaymentLaunchUri(payment);
await Launcher.LaunchUriAsync(uri);
```

####4. Handle callbacks from MobilePay
The callback from the success and failures is handled in an UriMapper.
In "App.xaml.cs" file, create an UriMapper and set the property of the RootFrame to a MobilePayUriMapper with the view that should be started.
```C#
RootFrame.UriMapper = new MobilePayUriMapper("/Views/MainPage.xaml");
```

In the MainPage.xaml.cs Loaded event handle the QueryString from the NavigationContext. The result is handled by the mobilePayService.
```C#
void MainPage_Loaded(object sender, RoutedEventArgs e)
{
    //Get result from the QueryString
    var queryString = NavigationContext.QueryString;
    await mobilePayService.PaymentResultHandler.HandlePaymentResultFromQueryStringAsync(queryString, 
       success =>
       {
           //TODO: here is where you deliver the product
       }, failureResult =>
       {
           //TODO: show an appropriate error message to the user.
       }
    );
}
```


### Window Phone 8.1 (Windows Runtime)
In this example we use "fruitshop", and you should not add this to your production app - this is just an example! 

####1. Add the SDK to your project
Install the NuGet ["MobilePay.SDK"](https://www.nuget.org/packages/MobilePay.SDK/).

####2. Enable appswitch
Add an file association to with the fileType ".fruitshop" and protocol "fruitshop" in the "Package.appxmanifest" file. The following xml is added inside the &lt;Application ID="App"&gt; tag.
```xml
<Extensions>
  <Extension Category="windows.protocol">
    <Protocol Name="fruitshop" />
  </Extension>
  <Extension Category="windows.fileTypeAssociation">
    <FileTypeAssociation Name="fruitshop">
      <SupportedFileTypes>
        <FileType>.fruitshop</FileType>
      </SupportedFileTypes>
    </FileTypeAssociation>
  </Extension>
</Extensions>
```

####3. Create your first payment
[Same as above.](#3-create-your-first-payment)

####4. Handle callbacks from MobilePay
In the App.xaml.cs override the OnActivated and OnFileActivated methods to handle the callback from MobilePay
The failure is handled in the OnActivated
```C#
protected override async void OnActivated(IActivatedEventArgs args)
{
    if (args.Kind == ActivationKind.Protocol)
    {
        ProtocolActivatedEventArgs protocolEventArgs = args as ProtocolActivatedEventArgs;
        await mobilePayService.PaymentResultHandler.HandlePaymentResultFromQueryStringAsync(protocolEventArgs.Uri, 
          success =>
          {
            //Success is newer being called here
          }, failureResult =>
          {
            //TODO: show an appropriate error message to the user.
          }
        );
    }
    base.OnActivated(args);
}
```

The success is handled in the OnFileActivated
```C#
protected override async void OnFileActivated(FileActivatedEventArgs args)
{
    await mobilePayService.PaymentResultHandler.HandlePaymentResultFromFileAsync(args.Files.OfType<IStorageFile>().First(), 
      success =>
      {
        //TODO: here is where you deliver the product
      }, failureResult =>
      {
        //Failure is newer being called here
      }
     );
    base.OnFileActivated(args);
}
```


###Window 10 (Mobile)
Install the NuGet ["MobilePay.SDK"](https://www.nuget.org/packages/MobilePay.SDK/).

####2. Enable appswitch
Add an file association to with the fileType ".fruitshop" and protocol "fruitshop" in the "Package.appxmanifest" file. The following xml is added inside the &lt;Application ID="App"&gt; tag.
```xml
<Extensions>
  <uap:Extension Category="windows.protocol">
    <uap:Protocol Name="fruitshop" />
  </uap:Extension>
  <uap:Extension Category="windows.fileTypeAssociation">
    <uap:FileTypeAssociation Name="fruitshop">
      <uap:SupportedFileTypes>
        <uap:FileType>.fruitshop</uap:FileType>
      </uap:SupportedFileTypes>
    </uap:FileTypeAssociation>
  </uap:Extension>
</Extensions>
```

####3. Create your first payment
[Same as above.](#3-create-your-first-payment)

####4. Handle callbacks from MobilePay
[Same as above.](#4-handle-callbacks-from-mobilepay-1)

###Examples of customizing different properties/settings of the SDK
    
####Server Callback URL

Set the optional Server Callback URL for server-to-server communication in order to receive instant feedback on current transaction. This enables merchants to react accordingly.

Max 255 characters and it must be an HTTPS:// endpoint

```C#
// Use your MobilePay service instance (described in "3. Create your first payment")
IMobilePayService mobilePayService = new MobilePayService("APPDK0000000000", Country.Denmark, "fruitshop", "fruitshop:failure");

// Set the callback URL
mobilePayService.ServerCallbackUrl = "https://example.com/appswitchstatus";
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

