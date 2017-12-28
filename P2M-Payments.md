## P2M Request Code [PAY]
java
```java
Intent intent = new Intent(MainActivity.this, MypoolinOrder.class);
Bundle bundle = new Bundle();
bundle.putString("merchantKey",<YOUR-MERCHANT-KEY>);//req
bundle.putString("merchantId",<YOUR-MERCHANT-ID>);//req
bundle.putString("orderId","<YOUR-ORDER-ID>");//req & should be unique for each transaction without special chars
bundle.putString("description","Morgan Payments");//req
bundle.putString("organizerName","<SENDER-NAME>");//req
bundle.putString("organizerMobile","<SENDER-MOBILE>"); //req
bundle.putString("organizerEmail","<SENDER-EMAIL>"); //req
bundle.putString("amount","<AMOUNT TO PAY>"); // int VALUE MIN 2 || MAX 100000 //req 
bundle.putString("paymentType",MypoolinConstants.P2M);//req 
bundle.putString("recipientName","Mypoolin");//req DO NOT CHANGE FOR P2M
bundle.putString("recipientId","mypoolin@yesbank");//req DO NOT CHANGE FOR P2M
bundle.putString("recipientMobile","9599771577");//req  DO NOT CHANGE FOR P2M
bundle.putString("recipientEmail","mypoolin@gmail.com");//req DO NOT CHANGE FOR P2M
bundle.putString("recipientBankAccountNumber","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientBankIFSC","");  //Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientBankMMID","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientAadharNo","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("requestType",MypoolinConstants.PAY);//req 
//NOTE : type of payment PAY / REQUEST / UPI_REQUEST 
intent.putExtras(bundle);
startActivityForResult(intent,<Your-int-request-code>);
``` 