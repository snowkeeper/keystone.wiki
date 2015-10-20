[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Email with Mandill Templates**
## Create an email using Mandrill templates

We will use the **Email** options `templateMandrillName` and `templateMandrillContent`.  

You can add template content when you create the instance and when you call `.send()`
```javascript
var Email = new keystone.Email({
    templateMandrillName: 'welcome',
    templateMandrillContent: [
	{
        "name": "header",
	    "content": "<h2>" + keystone.get('name') + "</h2>"
	}
    ],    
    mandrill: {
         // whether or not to turn on open tracking for the message
         track_opens: true,
         // whether or not to turn on click tracking for the message
         track_clicks: true, 
         // whether or not to expose all recipients in the "To" header for each email
         preserve_recipients: false, 
         // whether or not to automatically inline all CSS styles provided 
         // in the message HTML - only for HTML documents less than 256KB in size
         inline_css: true 
    }
});
Email.send({
	to: req.body.email,
	from: {
		name: 'from name',
		email: 'from@domain.tld'
	},
	subject: 'subject'
	templateMandrillContent: [
	    {
		    "name": "main",
	        "content": "custom html for main block"
	    }
	],
	mandrillOptions: {
		track_opens: false,
		track_clicks: false
	},
}, 
function(err, info) {
	//console.log(err, info);
});

```
