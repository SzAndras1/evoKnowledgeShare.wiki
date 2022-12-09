### User
| Get        | Post           | Delete  | Put     |
| ------------- |-------------| ----------| ----- |
| api/User/Users      | api/User/UserRange/{ids}    | api/User/Delete     | api/User/Update |
| api//User/User/{id}      | api/User/Create      |   api/User/Delete{id}     | api/User/UpdateRange |
### Note
| Get        | Post           | Delete  | Put     |
| ------------- |-------------| ----------| ----- |
| api/Note/all | api/Note/create | api/Note/delete | api/Note/update
| api/Note/{noteId} | api/Note/createRange | api/Note/deleteById/{id} |
| api/Note/byUserId/{userId} |
| api/Note/byTopicId/{topicId} |
| api/Note/byDescription/{description} |
| api/Note/byTitle/{title} |
### Topic
| Get        | Post           | Delete  |
| ------------- |-------------| ----------|
| api/Topic/Topics | api/Topic/Create | api/Topic/Delete
| api/TopicID/{id} |
### History
| Get        | Post           |
| ------------- |-------------|
| api/History/Histories | api/History/Create
| api/History/History/{id} |
