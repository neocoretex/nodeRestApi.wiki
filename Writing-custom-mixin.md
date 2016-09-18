The ability to write custom mixin is very important for a framework to be more `hackable`. The format for writing a mixin is pretty simple. Mixin are like express middleware, they take in params `req`,`res`,`next`. You can process the data in them and set `req.data` for data that needs to be rendered and `req.errors` for any errors that are encounteres. A sample mixin that supports get and post would be like

```
var mixin = {};

mixin.get = function(req,res,next) {
  req.model.find(req.context.filter,function(err,data){
    req.err = err;
    req.data = data;
    next(req,res);
  });
};

mixin.post = function(req,res,next) {
  var dataInstance = new req.model(req.body);
  dataInstance.save(function(err,data) {
    req.err = err;
    req.data = [data];
    next(req,res);
  });
};
module.exports = mixin;
```