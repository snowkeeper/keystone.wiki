[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Schema Plugins**

You can use [mongoose plugins](http://plugins.mongoosejs.com) to easily extend one or more models.

Consider we have a standard user model and want to flag the entries made by certain users.  We can use a plugin attached to each List.
<div class="code-header"><h4>flagUser.js</h4></div>
<pre><code class="language-javascript lang-javascript">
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
</code></pre>
<div class="code-header"><h4>models/post.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import flagUser from '../flagUser'
let Post = new Keystone.List('Post', { ... })
Post.schema.plugin(flagUser, { index: true })
</code></pre>
<div class="code-header"><h4>models/schedule.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import flagUser from '../flagUser'
let Schedule = new Keystone.List('Schedule', { ... })
Schedule.schema.plugin(flagUser, { index: true })
</code></pre>
