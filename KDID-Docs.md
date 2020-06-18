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

## KIDoc
```json
{
  "id": "did:kidchain:0123456789ABCDEF",

  "publicKey": [{
    "id": "did:example:123#_Qq0UL2Fq651Q0Fjd6TvnYE-faHiOpRlPVQcY_-tA4A",
    "type": "JwsVerificationKey2020",
    "controller": "did:example:123",
    "publicKeyJwk": {
      "crv": "Ed25519",
      "x": "VCpo2LMLhn6iWku8MKvSLg2ZAoC-nlOyPVQaO3FxVeQ",
      "kty": "OKP",
      "kid": "_Qq0UL2Fq651Q0Fjd6TvnYE-faHiOpRlPVQcY_-tA4A"
    }
  }, {
    "id": "did:example:123456789abcdefghi#keys-1",
    "type": "Ed25519VerificationKey2018",
    "controller": "did:example:pqrstuvwxyz0987654321",
    "publicKeyBase58": "H3C2AVvLMv6gmMNam3uVAjZpfkcJCwDwnZn6z3wXmqPV"
  }, {
    "id": "did:example:123456789abcdefghi#keys-2",
    "type": "Secp256k1VerificationKey2018",
    "controller": "did:example:123456789abcdefghi",
    "publicKeyHex": "02b97c30de767f084ce3080168ee293053ba33b235d7116a3263d29f1450936b71"
  }],

  "authentication": [
    "did:example:123456789abcdefghi#keys-1",
    {
      "id": "did:example:123456789abcdefghi#keys-2",
      "type": "Ed25519VerificationKey2018",
      "controller": "did:example:123456789abcdefghi",
      "publicKeyBase58": "H3C2AVvLMv6gmMNam3uVAjZpfkcJCwDwnZn6z3wXmqPV"
    }
  ],
  
```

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
