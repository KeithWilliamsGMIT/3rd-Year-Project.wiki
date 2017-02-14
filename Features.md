This page documents the views, API and features that are either already implemented or possibly will be implemented in the future.

### Views
This application will have five views, which are given in the table below with their corresponding URLs.

| View     | URL       |
| -------- | ----------|
| Register | /register |
| Login    | /login    |
| Search   | /search   |
| Contacts | /contacts |
| Messages | /messages |

### MVP (Minimum Viable Product)
The goal of the MVP is to allow users to find other users and send plain text messages to them. The following are the core features that were determined crucial in order for this application to be able to complete this goal. Each feature has a corresponding view, from which it is called, endpoint, which defines where to sent the request, type, which is the type of request and data, which needs to be sent with the request.

| Feature           | View          | Endpoint                                        | Type   | Data                |
| ----------------- |:-------------:| ----------------------------------------------- | ------ | ------------------- |
| Register          | Home          | /api/register                                   | POST   | Username & Password |
| Login             | Home          | /api/login                                      | POST   | Username & Password |
| Search Contacts   | Search        | /api/&lt;username&gt;/search                    | GET    | Username            |
| Add Contact       | Search        | /api/&lt;username&gt;/contacts/&lt;username&gt; | POST   |                     |
| Remove Contact    | Contacts      | /api/&lt;username&gt;/contacts/&lt;username&gt; | DELETE |                     |
| Retrieve Contacts | Contacts      | /api/&lt;username&gt;/contacts                  | GET    |                     |
| Choose Contact    | Contacts      | /api/&lt;username&gt;/contacts/&lt;username&gt; | GET    |                     |
| Retrieve Messages | Messages      | /api/&lt;channel&gt;/messages                   | GET    | Last Id & Step size |
| Send Message      | Messages      | /api/&lt;channel&gt;/message                    | POST   | Sender & Message    |

All the endpoints, except registration and login, should require the user to be authenticated.

### Advanced Features
After the MVP is complete, the following features can be added to make the application more appealing to the user.
+ Send multimedia (Images)
+ Create and search groups
+ Add profile picture
+ Sign up with Facebook, Google+ and other social networks
+ Share multimedia with social network (facebook, twitter etc)
+ Bot chat using Wit.ai
+ Speech to Message using Wit.ai