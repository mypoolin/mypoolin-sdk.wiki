### Request Code [Group Splitting]
* #### Sample Request Code
```java
Intent intent = new Intent(MainActivity.this, MypoolinOrder.class);
Bundle bundle = new Bundle();
bundle.putString("merchantKey",<YOUR-Group-MERCHANT-KEY>);//req
bundle.putString("merchantId",<YOUR-Group-MERCHANT-ID>);//req
bundle.putString("orderId", "test_id");
bundle.putString("description", "Dummy Test with SDK");
bundle.putString("organizerName", "Anagh Vijay");
bundle.putString("organizerMobile", "324234234");
bundle.putString("organizerEmail", "anaghvj@gmail.com");
bundle.putString("amount", "1000");
bundle.putString("paymentType", MypoolinConstants.GROUP);
bundle.putString("invitees", "");
bundle.putString("theme", "collect");
bundle.putString("myShare", "");
bundle.putString("numPeople", "");
bundle.putString("splitEqual", "");
bundle.putString("poolName", "Mypoolin Test Pool");
bundle.putString("mDeadline", "");
bundle.putInt("mCategoryCount", 5);
intent.putExtras(bundle);
startActivityForResult(intent, <Your-int-request-code>);

```
### Response
* #### Sample Response Code
```java
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
   super.onActivityResult(requestCode, resultCode, data);
   switch (requestCode) {
       case <your-request-code>:
           if (resultCode == RESULT_CANCELED) {
               Toast.makeText(MainActivity.this, "App: Failed", Toast.LENGTH_SHORT).show();
           } else if (resultCode == RESULT_OK) {
               if (data != null) {
                   if (data.getExtras().getBoolean("success")) {
                       data.getExtras().getString("response");
                     Bundle bundle = data.getExtras();
                     String response= bundle.getString("response");
//TODO: YOUR Code for storing and managing data.
                   }
                  }
               }
           }
           break;
   }
}
```
+ ###### Success
```java
Bundle{
  success => true;
  response => {
  "url": "https://mypoolin.com/app/Pool?id=24107&mobile=Zlpzc2pzRjRIUXVVWWVUVFhqb1Y3RjJYY0ZPZ0F5WE1ic0lkRU5IUVd4VT0=",
  "poolname": "Mypoolin Test Pool",
  "amount": 1000,
  "description": "Duumy Test Pay with SDK",
  "deadline": "2017-05-13",
  "isGift": 0,
  "numPeople": 2,
  "myShare": 500,
  "organizer": "Anagh Vijay",
  "organizerId": 24107,
  "memberDetails": [
    {
      "mobile": 9620276155,
      "id": 24107,
      "share": "500",
      "name": "Anagh Vijay",
      "email": "anaghvj@gmail.com",
      "fbID": "1075979215745548",
      "googleID": ""
    },
    {
      "mobile": 9783065646,
      "id": 36414,
      "isOrganizer": false,
      "is_invitee": true,
      "share": 500,
      "name": "Anagh Vijay"
    }
  ]
}
;
                                                                                                                                                }Bundle
```

⚛️ **NOTE** : Response Value will be `JSONObject` as follows:
```json
{
"url": "https://mypoolin.com/app/Pool?id=24107&mobile=Zlpzc2pzRjRIUXVVWWVUVFhqb1Y3RjJYY0ZPZ0F5WE1ic0lkRU5IUVd4VT0=",
  "poolname": "Mypoolin Test Pool",
  "amount": 1000,
  "description": "Duumy Test Pay with SDK",
  "deadline": "2017-05-13",
  "isGift": 0,
  "numPeople": 2,
  "myShare": 500,
  "organizer": "Anagh Vijay",
  "organizerId": 24107,
  "memberDetails": [
    {
      "mobile": 9620276155,
      "id": 24107,
      "share": "500",
      "name": "Anagh Vijay",
      "email": "anaghvj@gmail.com",
      "fbID": "1075979215745548",
      "googleID": ""
    },
    {
      "mobile": 9783065646,
      "id": 36414,
      "isOrganizer": false,
      "is_invitee": true,
      "share": 500,
      "name": "Anagh Vijay"
    }
  ]
}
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


### Notes (user level) - 
* The url received above is the one that would be used by the Organizer (person initiating the split) for managing and collecting his money back 
* Hence, kindly save the url in your database accordingly and then the list of these split requests can be shown to the user accordingly as per your UI and UX choices 
