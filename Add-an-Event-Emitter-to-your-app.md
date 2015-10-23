[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Event Emitter**

You can add Node's Event Emitter to your current app.

`npm i events util` or `jspm i events util`

## ES2015
<div class="code-header"><h4>Gab.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import {EventEmitter} from 'events'

class Gab extends EventEmitter {
	constructor() {
		super()
	}
}

export default new Gab()
</code></pre>

## ES5
<div class="code-header"><h4>Gab.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import {EventEmitter} from 'events'
import util from 'util'

class Gab {
	constructor() {
		super()
            EventEmitter.call(this);
	}
}

util.inherits(Gab, EventEmitter)

export default new Gab()
</code></pre>

<div class="code-header"><h4>Gab.js - using lodash</h4></div>
<pre><code class="language-javascript lang-javascript">
import {EventEmitter} from 'events'
import {extend} from 'lodash'

class Gab {
    constructor() {
            super()
	    EventEmitter.call(this);
    }
}

extend(Gab.prototype, EventEmitter.prototype)

export default new Gab()
</code></pre>

Then in your app import and use
<div class="code-header"><h4>App.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import Gab from './Gab.js'

Gab.emit('ready')
Gab.once('ready',() => {
    console.log('event fired once')
})

</code></pre>