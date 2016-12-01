## Get Table Endpoint
### This rest end point is used to obtain the original information from the tables. The end point takes in one query parameters: tableName. 

### If the tableName entered is a valid table within the DynamoDB, then it will return a Response with a String as its entity. This string is URLEncoded with 'UTF-8' encryption. Once decrypted, the result will contain a JSON string with several items concatenated together. Between each JSON item, there is the character '∑' that is used to distinguish the start and end of each item. 

### 