## Get Table Endpoint
This rest end point is used to obtain the original information from the tables. The end point takes in one query parameters: 'tableName'. 

If the tableName entered is a valid table within the DynamoDB, then it will return a Response with a String as its entity. This string is URLEncoded with 'UTF-8' encryption. Once decrypted, the result will contain a JSON string with several items concatenated together. Between each JSON item, there is the character '∑' that is used to distinguish the start and end of each item. 

To hit the End point, add '/rest/getTable' to the base URL

## Add Item REST Endpoint
This rest end point is used to add an item to an existing table. This end point takes in two query parameters: 'tableName' and an 'item'

There exist an Item class that is used to add an Item to the DynamoDB and can be found under AWS Documentation. The Item object must contain the correct number of attributes for the table that it will be inserted into.

When passing an item as a query parameter, make sure that the converted the Item object to its JSON form and encode the string using 'UTF-8' encryption. 

Once you hit the rest end point, you will receive a Response that provides the result of trying to add an item. 

To hit the End point, add '/rest/addItem' to the base URL

[Link to Item Documentation](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/dynamodbv2/document/Item.html)

## Delete Item REST Endpoint
This rest end point is used to delete an existing item from a table. This rest end point takes in two query parameters: 'tableName' and ID of item being deleted 'key'.

Once you hit the rest end point, you will receive a Response that provides the result of trying to add an item.

To hit the End point, add '/rest/deleteItem' to the base URL

## Adding User REST Endpoint
This rest end point is used to add a new user account to the table. It takes in: Facebook ID, First Name and Last Name. 

Once you hit the rest end point, you will receive a Response that provides the result of trying to an a new user. 

To hit the End point, add '/rest/addUsers' to the base URL

## Updating User Info REST Endpoint
This rest end point is used to update a user's account information within the Database. 

To be continued
