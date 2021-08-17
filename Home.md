Welcome to the user-rule-store wiki!

# API:

## Save

## FindBy
Allows to query rules based on the following parameters with respective priority
1. id
1. ruleId | user
1. ruleName | user
1. user

The query parametes are URI encoded as Request Parameters
## GetAll

## Update
Allows to update the following parameters
* ExpiryAt
* State (TODO)

based on a query extracted from the request. The query has the same search criteria as FindBy

## Delete
Delete entries based on query extracted from the request body. The query has the same search criteria as FindBy
ideally we should delete based on Id or Query parameters - TBD

## DTO

    {
        "id": unique Identifier by MongoDb - Generated,
        "ruleId": Rule Identifier - Provided,
        "user": User - Provided,
        "ruleName": rule name - Provided,
        "createdAt": Created DateTime - Provided Or Generated default,
        "expireAt": Expiry DateTime - Provided 
        "state": Rule State
    }

|  tag | type  |  default |  mandatory |  format |
|---|---|---|---|---|
|  id |  String | generated  |  on response |   |
|  ruleId |  String |  Provided |   |   |
|  ruleName |  String |  Provided |   |   |
|  user |  String |  Provided |  yes |   |
|  expiredAt |  String : |  Provided |  no |  YYYY-MM-DDTHH:mm:ss |
|  state |  String |  Provided |  no | see Rule States  |


### Rule states
* CREATED  (default)
* ACK
* CONSUMED
* IGNORED
* EXPIRED