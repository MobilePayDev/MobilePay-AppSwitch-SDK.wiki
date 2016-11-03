When making a payment through the AppSwitch SDK three different types of payments can be selected. This page will describe each of them and how they differ.

### Capture
This is the default type of payment. When making a Capture payment, the SDK is responsible for both reservation, validation and capture of the money. This means the money will be captured immediately. This also simplifies the flow, since no external service integration is needed. When the transaction is made, the function _getAmountWithdrawnFromCard_ will hold the amount captured during the payment.

### Reserve
When doing a Reserve, the actual capture of the money is not performed by the SDK. It is therefore up to the merchant to capture the money later. This can be done through a separate backend calling specific services at Danske Bank. In this scenario _getAmountWithdrawnFromCard_ will hold the amount reserved on the card. This will be the same amount as was requested for reservation.

**This is a more complex setup requiring a backend solution. Please contact Danske Bank before using Reserve payment type.**

### Partial Capture
A Partial Capture is conceptually the same as a Reserve with one important distinction: This payment type allows capturing part of the amount initially reserved. Just as with Reserve, the actual capture has to be made later through a separate backend call. In this scenario _getAmountWithdrawnFromCard_ will hold the amount available for reservation. This amount can be less than the requested amount - for example if the MobilePay limit was reached.

**This is a more complex setup requiring a backend solution. Please contact Danske Bank before using Partial Capture payment type.**