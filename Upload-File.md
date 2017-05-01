It is possible to upload a file to the server.

Form is submitted via POST method to '/file-upload' then the client is redirected to the main page. The middleware used to service uploaded files is _multer_.

The uploaded files are stored in an _images_ folder under the _app_ folder that is served as assets folder via _systemjs_.