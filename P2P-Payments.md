### Request Parameters [PAY/REQUEST/UPI_REQUEST][P2P] [1-to-1] [1-to-n]

| params |      type|  required| note/value|
|:----------|:-------------:|------:| :------|
| merchantKey  | String  |  yes | 
| merchantId  | String  |  yes | 
| orderId  | String  |  yes |should be **unique** foreach transaction<br>and without special chars except **`\|`** |
| description  | String  |  optional |
| organizerName  | String  |  optional |
| organizerMobile  | String  |  optional |
| organizerEmail  | String  |  optional |
| amount  | int   |  yes | MIN:2 <br>MAX: 100000 | 
| paymentType  | String  |  yes | P2P
| recipientName  | String  |  optional | 
| recipientId  | String  |  optional | if providing Account/IFSC instead of user UPI Address
| recipientMobile  | String  |  optional | 
| recipientEmail  | String  |  optional | 
| recipientBankAccountNumber  | String  |  optional | optional IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
| recipientBankIFSC  | String  |  optional | optional IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
| recipientBankMMID  | String  |  optional | optional IF RECEIPIENT VIRTUAL ADDRESS or Bank ACC & IFSC NOT KNOWN
| recipientAadharNo  | String  |  optional | optional IF RECEIPIENT VIRTUAL ADDRESS or Bank ACC & IFSC & MMID NOT KNOWN
| requestType  | String  |  yes | **PAY**: Normal UPI Payment <br> **REQUEST**: Collect Request via Mypoolin [UPI payment via Mypoolin App (Merchant Section)]<br> **UPI_REQUEST**: Collect Request via UPI
| brandURI | String | optional | optional for your brand image to show in SDK
| recipientsDetails | Serializable | optional | optional, for Multipay

### Request Code [Pay] [P2P] [1-to-1]
##### java
```java
Intent intent = new Intent(MainActivity.this, MypoolinOrder.class);
Bundle bundle = new Bundle();
/**CHECK PARAMS TABLE FOR OPTIONAL VALUES**/
/**OPTIONAL PARAMS SHOULD BE PASSED AS BLANK ELSE YOU WILL GET NULL POINTER EXCEPTION**/
bundle.putString("merchantKey",<YOUR-P2P-MERCHANT-KEY>);
bundle.putString("merchantId",<YOUR-P2P-MERCHANT-ID>);
bundle.putString("orderId","<YOUR-ORDER-ID>");//req & should be unique for each transaction without special chars
bundle.putString("description",<MERCHANT-NAME> Payments");
bundle.putString("organizerName","<SENDER-NAME>");
bundle.putString("organizerMobile","<SENDER-MOBILE>");
bundle.putString("organizerEmail","<SENDER-EMAIL>");
bundle.putString("amount","<AMOUNT TO PAY>"); // int VALUE MIN 2 || MAX 100000 //req 
bundle.putString("paymentType",MypoolinConstants.P2P);
bundle.putString("recipientName", "<RECIPIENT-NAME>");
bundle.putString("recipientId", "<RECIPIENT-VPA>");
bundle.putString("recipientMobile", "<RECIPIENT-MOBILE>");
bundle.putString("recipientEmail", "<RECIPIENT-EMAIL>");
bundle.putString("recipientBankAccountNumber","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientBankIFSC","");  //Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientBankMMID","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("recipientAadharNo","");//Not for UPI Request
//OPTIONAL IF RECEIPIENT VIRTUAL ADDRESS NOT KNOWN
bundle.putString("requestType",MypoolinConstants.PAY);
//NOTE : type of payment PAY / REQUEST / UPI_REQUEST 
Uri uri = Uri.parse("android.resource://" + getPackageName() + "/mipmap/ic_launcher");
// Provide any brand image URI above. URLs also works here. 
bundle.putString("brandURI", uri.toString()); // for your brand image at SDK loader
intent.putExtras(bundle);
startActivityForResult(intent,<Your-int-request-code>);
``` 
### Request Code [Pay] [P2P] [MULTIPAY] [1-to-n]
For P2P Multipay 
* create `RecipientDetails` objects (class availble in Mypoolin SDK) as described in the sample code snippet.
> ```java
> RecipientDetails recipient1 = new RecipientDetails();
> recipient1.setAccountNumber("");
> recipient1.setIfsc("");
> recipient1.setAmount("1.00");
> recipientsDetail.add(recipient1);
> ```
* add it to the ArrayList of RecipientDetails objects.
> ```java
> ArrayList<RecipientDetails> recipientsDetail = new ArrayList<>();
> ```
* pass the serialized arraylist to the bundle
> ```java
> bundle.putSerializable("recipientsDetails", recipientsDetail);
> ```

### Request Code [UPI Request] [P2P] [1-to-1]
For UPI P2P REQUEST
Use the `MypoolinConstants.UPI_REQUEST` in `requestType`

```java
bundle.putString("requestType",MypoolinConstants.UPI_REQUEST);
``` 
### Request Code [Request] [P2P] [1-to-1]
For P2P REQUEST on Mypoolin App
Use the `MypoolinConstants.REQUEST` in `requestType`

```java
bundle.putString("requestType",MypoolinConstants.REQUEST);
```
## Response
```java
onActivityResult(int requestCode, int resultCode, Intent data){}
```

| RESULT CODES| Status|
|:---|:---:|
|RESULT_CANCELED| failed|
|RESULT_OK| success|

### Sample Response Code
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
                    String​ ​​orders ​=​ ​bundle.getString("orders"); 
                    //… other values in bundle
                }
            }
            break;
        }
    }
```
> **NOTE** : You will receive your initiated `orderId` as in `merchantOrderId`

#### Response Bundles
* ###### Success
     ###### Normal Response
```java
Bundle{                                               
	pgMeTrnRefNo => 41595697;
	orderNo => 44688I44688I1504525973IU;
	orders => [];
	status => S;
	payerVA => anaghvj@ybl;
	payerIfsc => NA;
	add1 => NA;
	add2 => NA;
	add3 => NA;
	add4 => NA;
	add5 => NA;
	add6 => NA;
	add7 => NA;
	add8 => NA;
	add9 => NA;
	add10 => NA;
	refId => 724717479385;
	approvalCode => NA;
	statusDesc => Transaction Collect request initiated successfully;
	txnAmount => 2;
	payerAccName => NA;
	npciTxnId => YESB585CBEFEB5D640FDE05400144FF8F47;
	responsecode => NA;
	payerAccountNo => NA;
	tranAuthdate => 2017:09:04 05:22:55;
	merchantOrderId => test;
}Bundle
```

###### Multipay Response

**NOTE** : Orders Values will be in JSONArray :
```json
"orders": [
    {
      "accountNumber": "881001986433",
      "amount": "1",
      "ifsc": "DBSS0IN0811",
      "order_id": "34430I34430I1491999174IU",
      "queue_id": "QUEUEI881001986433I1492009402000IU"
    },
    {
      "accountNumber": "9620276155",
      "amount": "1",
      "ifsc": "RATN0123456",
      "order_id": "34430I34430I1491999174IU",
      "queue_id": "QUEUEI9620276155I1492009402000IU"
    }
  ]
```
#### Sample Multipay Response
```java
Bundle{
        pgMeTrnRefNo => 6165572;
        orderNo => 17433I17433I1491639570IU;
        orders => [
        {
        "accountNumber": "881001986433",
        "amount": "1",
        "ifsc": "DBSS0IN0811",
        "order_id": "34430I34430I1491999174IU",
        "queue_id": "QUEUEI881001986433I1492009402000IU"
        },
        {
        "accountNumber": "9620276155",
        "amount": "1",
        "ifsc": "RATN0123456",
        "order_id": "34430I34430I1491999174IU",
        "queue_id": "QUEUEI9620276155I1492009402000IU"
        }
        ];
        status => S;
        payerVA => anaghvijay@yesbank;
response=> txnId=17433I17433I1491639570IU&responseCode=00&ApprovalRefNo=218426&Status=S&txnRef=709813218426;
        payerIfsc => BARB0VNKOTA;
        add1 => NA;
        add2 => NA;
        add3 => NA;
        add4 => NA;
        add5 => NA;
        add6 => NA;
        add7 => NA;
        add8 => NA;
        add9 => NA;
        add10 => NA;
        refId => 709813218426;
        approvalCode => 218426;
        statusDesc => Transaction Success;
        txnAmount => 2.00;
        payerAccName => Anagh Vijay;
        npciTxnId => YESB4CA4668890E13622E0538B24000A088;
        responsecode => 00;
        payerAccountNo => XXXXXX6144;
        tranAuthdate => 2017:04:08 01:49:51;
        merchantOrderId => test;
}Bundle

```
+ ###### User Back pressed/cancelled on Non-Fatal/Fatal errors
   - ###### User Cancelled
> ```java
> Bundle{                                               	
>  status => F;
>  statusDesc => User Canceled;
>  merchantOrderId => null;
>  merchantOrderId => test;
> }Bundle
> ```
   - ###### Exceptions
> ```java
> Bundle{                                               	
>  status => F;
>  statusDesc => org.json.JSONException: No value for error_codez;
>  merchantOrderId => test;
> }Bundle
> ```
   - ###### Transactional Errors
> ```java
> Bundle{                                               	
>  status => F;
>  statusDesc => Merchant is not allowed to make this type of transaction;
>  error_code => ERR05;
>  merchantOrderId => test;
> }Bundle
> ```
+ #### Cancelled Properly by user / Bank Side cancelled
> ```java
> Bundle{                                               	
>  pgMeTrnRefNo => ;
>  orderNo => 17365I17365I1488373224IU;
>  status => MC07;
>  payerVA => NA;
>  add1 => ;
>  add2 => ;
>  add3 => ;
>  add4 => ;
>  add5 => ;
>  add6 => ;
>  add7 => ;
>  add8 => ;
>  add9 => NA;
>  add10 => NA;
>  refId => NA;
>  approvalCode => NA;
>  statusDesc => Cancel by user;
>  txnAmount => 2;
>  npciTxnId => NA;
>  responsecode => NA;
>  tranAuthdate => NA;
>  merchantOrderId => test;
> }Bundle
> ```