Welcome to the user-rule-store wiki!

# API:
The following secction will describe the API's available with live samples request/response. 
The bodies are represented by DTO (see DTO section)

## Save

**URI:** /rule 

**METHOD:** POST

**Request BODY:** 

    {
        "ruleId": "20982",
        "user": "Joe123"
        "ruleName": "rule_1",
        "expireAt": "2021-08-17T12:30:00" 
        "state": CREATED
    }

**Response BODY:**

    {
        "id": "f09338f7788"
        "ruleId": "20982",
        "user": "Joe123"
        "ruleName": "rule_1",
        "createdAt":"2021-08-17T10:30:00"
        "expireAt": "2021-08-17T12:30:00" 
        "state": CREATED
    }

## FindBy
Allows to query rules based on the following parameters with respective priority
1. id
1. ruleId | user
1. ruleName | user
1. user

The query parametes are URI encoded as Request Parameters

**URI:** /rules

**METHOD:** GET

** Query parameters:** eg:&user=joe&ruleName=rule_1

** Response BODY:**

    [
        {
            "ruleId": "20982",
            "user": "Joe123"
            "ruleName": "rule_1",
            "expireAt": "2021-08-17T12:30:00" 
            "state": CREATED
        }
    ]

## GetAll
Get All stored Rules. No query is applied

**URI:**
**METHOD:**
** Request BODY:**
** Response BODY:**

## Update
Allows to update the following parameters
* ExpiryAt
* State (TODO)

based on a query extracted from the request (see DTO). The query has the same search criteria as FindBy

**URI:** /rule 

**METHOD:** PUT

**Request BODY:** 

    {
        "id": "f09338f7788"                  <- search by Id 
        "expireAt": "2021-08-17T12:30:00"    <- muable
        "state": ACK                         <- mutable
    }

The body can ommit the Id and have other search criteria such as (ruleName and user) or (ruleId and user)

**Response BODY:**

    {
        "id": "f09338f7788"
        "ruleId": "20982",
        "user": "Joe123"
        "ruleName": "rule_1",
        "createdAt":"2021-08-17T10:30:00"
        "expireAt": "2021-08-17T12:30:00" 
        "state": CREATED
    }

## Delete
Delete entries based on query extracted from the request body. The query has the same search criteria as FindBy
ideally we should delete based on Id or Query parameters - TBD

**URI:**
**METHOD:**
** Request BODY:**
** Response BODY:**
***


# DTO

    {
        "id": unique Identifier by MongoDb - Generated,
        "ruleId": Rule Identifier - Provided,
        "user": User - Provided,
        "ruleName": rule name - Provided,
        "createdAt": Created DateTime - Provided Or Generated default,
        "expireAt": Expiry DateTime - Provided 
        "state": Rule State
    }

|  tag | type  |  default |  mandatory |  format |Mutable|
|------|-------|----------|------------|---------|-------|
|  id |  String | generated  |  on response |   |no|
|  ruleId |  String |  Provided |   |   |no|
|  ruleName |  String |  Provided |   |   |no|
|  user |  String |  Provided |  yes |   |no|
|  expiredAt |  String : |  Provided |  no |  YYYY-MM-DDTHH:mm:ss |yes|
|  state |  String |  Provided |  no | see Rule States  |yes|


### Rule states
* CREATED  (default)
* ACK
* CONSUMED
* IGNORED
* EXPIRED