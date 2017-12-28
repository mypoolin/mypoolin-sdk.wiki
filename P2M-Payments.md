## P2M Request Parameters

| params |      type|  required| note/value|
|:----------|:-------------:|------:| :------|
| merchantKey  | String  |  yes | 
| merchantId  | String  |  yes | 
| orderId  | String  |  yes |should be **unique** foreach transaction<br>and without special chars except **`\|`** |
| description  | String  |  yes |
| organizerName  | String  |  yes |
| organizerMobile  | String  |  yes |
| organizerEmail  | String  |  yes |
| amount  | int   |  yes | MIN:2 <br>MAX: 100000 | 
| paymentType  | String  |  yes |
| recipientName  | String  |  yes | DO NOT CHANGE FOR P2M
| recipientId  | String  |  yes | DO NOT CHANGE FOR P2M
| recipientMobile  | String  |  yes | DO NOT CHANGE FOR P2M
| recipientEmail  | String  |  yes | DO NOT CHANGE FOR P2M
| recipientBankAccountNumber  | String  |  no| IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
| recipientBankIFSC  | String  |  no| IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
| recipientBankMMID  | String  |  no| IF RECEIPIENT VIRTUAL ADDRESS or Bank ACC & IFSC NOT KNOWN
| recipientAadharNo  | String  |  no| IF RECEIPIENT VIRTUAL ADDRESS or Bank ACC & IFSC & MMID NOT KNOWN
| requestType  | String  |  yes |	

## Request Code [PAY] [P2M]
##### java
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

## Response
```java
onActivityResult(int requestCode, int resultCode, Intent data){}
```

|RESULT CODES|
|:---|
|RESULT_CANCELED|
|RESULT_OK|

## Sample Response Code
```java
@Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        switch (requestCode) {
        case <your - request - code >:
            if (resultCode == RESULT_CANCELED) {
                Toast.makeText(MainActivity.this, "App: Failed", Toast.LENGTH_SHORT).show();
            } else if (resultCode == RESULT_OK) {
                if (data != null) {
                    if (data.getExtras().getBoolean("success")) {
                        data.getExtras().getString("response");
                        Toast.makeText(MainActivity.this, data.getExtras().getString("response"), Toast.LENGTH_SHORT).show();
                    }
                    Toast.makeText(MainActivity.this, "App: success", Toast.LENGTH_SHORT).show();

                    Bundle bundle = data.getExtras();
                    String pgMeTrnRefNo = bundle.getString("pgMeTrnRefNo");
                    String orderNo = bundle.getString("orderNo");
                    String txnAmount = bundle.getString("txnAmount");
                    String tranAuthdate = bundle.getString("tranAuthdate");
                    String statusCode = bundle.getString("status");
                    String statusDesc = bundle.getString("statusDesc");
                    String responsecode = bundle.getString("responsecode");
                    String approvalCode = bundle.getString("approvalCode");
                    String payerVA = bundle.getString("payerVA");
                    String npciTxnId = bundle.getString("npciTxnId");
                    String refId = bundle.getString("refId");
                    String payerAccountNo = bundle.getString("payerAccountNo");
                    String payerIfsc = bundle.getString("payerIfsc");
                    String payerAccName = bundle.getString("payerAccName");
                    //… other values in bundle
                }
            }
            break;
        }
    }
```
>** NOTE** : You will receive your initiated `orderId` as in `merchantOrderId`
