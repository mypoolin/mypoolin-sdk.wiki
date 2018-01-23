## (OPTIONAL) As this is already integrated into the payment flow

### Registration Request 
```java
        Intent i = new Intent(<YOUR-CONTEXT>, UPIRegisterActivity.class);
        Bundle bundle = new Bundle();
        bundle.putString("merchantId", <Merchant_Id>);//mandatory
        bundle.putString("merchantKey", <Merchant_KEY>);//mandatory
        bundle.putString("orderId", <MERCHANT-UNNIQUE-ORDER-ID>);//mandatory
        bundle.putString("organizerName", <ORGANIZER-NAME>);//mandatory
        bundle.putString("organizerMobile", <ORGANIZER-MOBILE>);//mandatory
        bundle.putString("organizerEmail", <ORGANIZER-EMAIL-ID>);//optional
        i.putExtras(bundle);
        startActivityForResult(i, <YOUR-RQUEST-CODE>);
```
### Registration Response

#### Success
```java
Bundle{
          virtualAddress => 9783065646avjlabs@yesbank;
          pgMeTrnRefNo => 189240060;
          lkeysFlag => ;
          smsGateWayNo => ;
          regMsg => ;
          deviceStatus => DR;
          status => S;
          mobileNo => 9783065646;
          add1 => NA;
          add2 => NA;
          add3 => NA;
          add4 => NA;
          add5 => NA;
          add6 => NA;
          add7 => NA;
          add8 => NA;
          add9 => NA;
          flowIMEINo => ;
          add10 => NA;
          simNo => ;
          statusDesc => Device already registered.;
          statusdesc => Register Successfully;
          smsEncKey => ;
          yblRefNo => 189240060;
          simState => ;
          smsContent => ;
          smsStatus => ;
          simStatus => ;
          merchantTxnId => YES941DDA94E035491EA554E5F581C;
          merchantOrderId => test;
          
         }Bundle
```
