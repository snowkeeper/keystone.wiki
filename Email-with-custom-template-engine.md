[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Email Templating**
## Create an email with a custom template engine

We will use the **Email** options `templateEngine`, `templateCompile` and `templateRender`.  

### `templateEngine`  
Add the template engine of choice
```javascript
templateEngine: require('nunjucks')
```
### `templateCompile`   
This function should return a function that can be rendered or whatever you require to work in `templateRender`. 
```javascript
templateCompile: function(engine, contents, opts, path) {
    //calling compile() on the nunjucks engine, and returning the compiled template 
    return engine.compile(contents, opts, path); 
}
```
### `templateRender`    
This function receives the compiled template and any locals.  It should return the final html.
```javascript
templateRender: function(template, locals) {
    //calling the nunjucks compiled template render()
    return template.render(locals); 
}
```
### Full Example Using Nunjucks
```javascript
var Email = new keystone.Email({
    templateName: 'contact',
    templateExt: 'html',
    templateEngine: require('nunjucks'),
    templateCompile: function(engine, contents, opts, path) {
        return engine.compile(contents, opts, path); 
    },
    templateRender: function(template, locals) {
        return template.render(locals); 
    },
    mandrill: {
        //mandrill options here...
    }
});
Email.send({
    subject:'Your  account information',
    tags:'new user',
    to:newUser.realEmail,
    fromName:'Account Team',
    fromEmail:'support@domain.tld',
    enquiry: {
        _: require('lodash'),
        name:newUser.name.first+'  '+newUser.name.last,
        email:newUser.realEmail,
        html:''
    }
},function(err,info){
    //console.log(err,'New user email sent',info);
});

```
