As discussed in the [technologies](https://github.com/KeithWilliamsGMIT/3rd-Year-Project/wiki/Technologies) page of this Wiki, MongoDB was used in this project for persistence. This section of the Wiki describes how exactly what data is stored and how it's stored.

#### Documents
MongoDB stores three different types of documents. These documents represent users, contacts and messages and are stored in JSON format.

##### Users
User documents are stored in a collection called `users-collection`.

```
{
    "_id" : ObjectId("58df8ec665a8b02c205c8217"),
    "username": "user1",
    "password": "$2b$12$znSJQ1V2qqh7o0gAz6COH.gfx2A2riCeKQcKxRTGn8xPshAf4G6he"
}
```

##### Contacts
Contact documents are stored in a collection called `contacts-collection`.

```
{
    "_id" : ObjectId("58df947c65a8b04fd46cd454"),
    "contacts": ["user1", "user2"],
    "created": "2017-04-01T11:12:35.033769",
    "channel": "ce5796de-1ead-11e7-bc6a-b8ee65398389"
}
```

##### Messages
Message documents are stored in a collection called `messages-collection`.

```
{
    "_id" : ObjectId("58e0c63965a8b039584f5af8"),
    "channel": "id",
    "sender": "user1",
    "message": "Hello",
    "date": "2017-04-02T10:36:56.063779"
}
```