`express-rest-framework` needs three main things to function
* **JSON Document** : This descibes the api
* **Mixin** : This is where the actual data is generated
* **Serializer** : This is where the processed data is formatted and results rendered

There are some sample `mixins` and `serializers` already in the github repository which gives a fair idea about implementing custom of each of them. For this we are going to be using them. We will be creating a simple feedback api that takes in the feedback from users and shows a list of them.

### Defining models

First we need to define our mongoose models. Although this has no relation to the framework but just to give an example i am defining a sample model

```
var mongoose = require('mongoose');
var Schema = mongoose.Schema;
var feedbackSchema = new Schema({
  email: String,
  content: String
});
module.exports = mongoose.model('Feedback',feedbackSchema);
```

The above schema is that of a simple feedback system that takes in email and content.

### Json document
Now we need to actually start defining that api from the models
```
{
  "serializer":"express-rest-framework/serializers/json-serializer",
  "rules":{
     "/feedback":{
      "db":"feedback",
      "modelName":"feedback",
      "mixin":"express-rest-framework/mixin/listViewMixin",
      "fields":["email","content"],
      "filter":{}
    }
  }
}
```

The above code descibes the framework to create a `feedback` route which has fields `email` and `content` public and no filter specified. The model that it needs to refer for the same is feedback. Let us save this file as `api.json`

>> Remember multiple routes can have same models

### Putting things together

Finally in order to put things together we need to link it to express app. Refer to the following code
```
var express  = require('express');
var mongoose = require('mongoose');
var fs  = require('fs');
var bodyParser = require('body-parser')
var app = express();
var server = require('http').createServer(app);
app.use(bodyParser.json())

mongoose.connection.on('open', function (ref) {
  console.log('Connected to mongo server.');
});
mongoose.connection.on('error', function (err) {
  console.log('Could not connect to mongo server!');
  console.log(err);
});
mongoose.connect('mongodb://localhost/test');
var models = {
  "blog": require('./models/blog.js')
};

var content = fs.readFileSync('api.json','utf8');
var context = JSON.parse(content);
require('express-rest-framework')(app,context,models);
server.listen(3000,function() {
  console.log("Express server on port 3000");
});
module.exports = server;
```
Notice that `express-rest-framework` takes in the express app instance and models apart from the json document that we wrote above.

### Validating the api

You can simply visit `localhost:3000/feedback` in browser and you will see a list of json results from the database.