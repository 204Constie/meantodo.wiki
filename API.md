The backend provides RESTfull API.

API methods:
* '/api/todos/:uname' GET _:uname_ stands for username: access all the data stored for the user
* '/api/todo/:id' GET _:id_ stand for document id: access one document from the database of the user
* '/api/todo' POST: if body has no id element then it adds a new document, else it updates an existing document
* '/api/todo' DELETE: deletes a document from the database that is identified by the received body's id