[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Schema Plugins**

You can use [mongoose plugins](http://plugins.mongoosejs.com) to easily extend one or more models.

Consider we have a standard user model and want to flag the entries made by certain users.  We can use a plugin attached to each List.
```javascript
// flagUser.js
import keystone from 'keystone'
let Types = keystone.Field.Types
let flagged = keystone.get('my flagged users array')

export default (schema, options) {
    schema.add({ flagged: {
        user: Types.Relationship
        time: Types.Date
    })
  
    schema.pre('save', function (next) {
        if(flagged.indexOf(this._req_user) > -1) {
            this.flagged.user = this._req_user
            this.flagged.time = = new Date
        }
        next()
    })
  
    if (options && options.index) {
        schema.path('flagged').index(options.index)
    }
}

// post.js
import flagUser from './flagUser'
let Post = new Keystone.List('Post', { ... })
Post.schema.plugin(flagUser, { index: true })

// schedule.js
import flagUser from './flagUser'
let Schedule = new Keystone.List('Schedule', { ... })
Schedule.schema.plugin(flagUser, { index: true })
```
