## Inherent Attribute
`gender` : string, mandatory -   
`birth` : object, mandatory -  `year`,`month`,`day`,`time`,`country`,`place`  

## Assigned Attribute
`name`  
`nationality`  
`home_address`  
`social_number`  
`phone_number`

## Accumulated Attribute
`location`  
`reputation`  
`services`  

## Proof
`issuer`
`issuer_signature`

## Sample
```json
{
   "gender":"F",
   "birth": {
       "year": 1974,
       "month": 12,
       "day": 5,
       "county": "KR",
       "place": "some place"
    },

    "name":"MyName",
    "nationality": "KR",
    "home_address": "MyHome is...",
    "social_number": "123434332-3423",
    "phone_number": "+821099992222",
    
    "issuer": "0987654321ABCDEFABCD0987654321ABCDEFABCD",
    "issuer_signature": "ABCDEFABCD0987654321ABCDEFABCD0987654321ABCDEFABCD0987654321ABCD"
    
    "location": "39.342342,128.31423423",
    "reputation": "some",
    "services":[
         "id@service.com",
         "id2@service.com"
    ]
}
```
