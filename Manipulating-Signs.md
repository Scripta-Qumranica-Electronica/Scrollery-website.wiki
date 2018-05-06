# Signs Proper

## Add Sign

## Remove Sign

**standalone**
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "removeSigns",
  "scroll_version_id":"808",
  "sign_id":[
    998112,
    998113
    ... etc
  ]
}
```

**as a batch**
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "requests": {
     "0":{
        "transaction":"removeSigns",
        "scroll_version_id":"808",
        "sign_id":[
          998112
          998113
          ... etc
        ]
     }
  }
}
```

# Sign Attributes
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "modifySignAttribute",
  "scroll_version_id": 1606,
  "signs": [
    {
      "sign_char_id": 543895,
      "attributes": [
        {
          "attribute_value_id": 21,
          "attribute_numeric_value": null,
          "sequence": 1
        }
      ]
    }
  ]
}
```