# Signs Proper

## Add Sign

**standalone**
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "addSigns",
  "signs":
    [
      {
        "sign": "א",
        "previous_sign_id": 7,
        "uuid": "{INSERT_YOUR_SIGN_UUID}",
        "next_sign_id": 6
      },
      ...
    ]
}
```

**as a batch**
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "requests": {
     "0":{
      "transaction": "addSigns",
      "signs":[
        {
          "sign": "א",
          "previous_sign_id": 7,
          "uuid": "{INSERT_YOUR_SIGN_UUID}",
          "next_sign_id": 6
        },
        ...
      ]
    }, ...
  }
}
```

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

# Add variant sign char value
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "addSignCharVariant",
  "scroll_version_id": 1606,
  "sign_id": 7867,
  "character": "ג",
  "main": 0
}
```

# Remove sign char value
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "removeSignChar",
  "scroll_version_id": 1606,
  "sign_char_id": 7867,
}
```

# Add ROI
```json
{
  "SESSION_ID": "{INSERT_SESSION_ID}",
  "transaction": "addROI",
  "scroll_version_id": 1606,
  "sign_char_id": 7867,
  "poly": {A GEOJSON Multipolygon},
  "transform_matrix": {A JSON transform matrix},
  "values_set": 1,
  "exceptional": 0
}
```