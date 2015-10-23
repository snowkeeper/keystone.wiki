[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Custom Model Validation**

Keystone's List feature is a wrapper aroung Monggose that provides some additional functionality.  

This means you can use any valid Mongoose parameters and  queries.  We can take advantage of this to add custom validation to fields in our model.

<div class="code-header"><h4> via @freder on our gitter page:</h4></div>
<pre class="language-javascript"><code class="language-javascript">
// custom validation
// either english or farsi title must be provided
function validateTitle(value) {
    return !(this.titleEnglish.trim() === '' && this.titleFarsi.trim() === '');
}
var eitherEnglishOrFarsiTitleRequired = {
    validator: validateTitle,
    msg: 'Either an english or a farsi title is required'
};


Article.add({
    titleEnglish: { label: 'English title', type: Types.Text, required: false, default: '', validate: [eitherEnglishOrFarsiTitleRequired], initial: true },
    titleFarsi: { label: 'Farsi title', type: Types.Text, required: false, default: '', initial: true },
});
</code></pre>