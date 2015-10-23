[**Learn**](Home) > [**Code Examples**](Code-Examples) > **Event Emitter**

You can add Node's Event Emitter to your current app.

`npm i events` or `jspm i events`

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
var EventEmitter = require('events').EventEmitter

function Gab (){
    EventEmitter.call(this);
}

Gab.prototype = new EventEmitter;

module.exports =  new Gab()
</code></pre>

<div class="code-header"><h4>Gab.js - using lodash</h4></div>
<pre><code class="language-javascript lang-javascript">
var EventEmitter = require('events').EventEmitter
var extend = require('lodash').extend

function Gab (){
    EventEmitter.call(this);
}

extend(Gab.prototype, EventEmitter.prototype)

module.exports =  new Gab()

</code></pre>

## Your App
<div class="code-header"><h4>App.js</h4></div>
<pre><code class="language-javascript lang-javascript">
import Gab from './Gab.js'

Gab.emit('ready')
Gab.once('ready',() => {
    console.log('event fired once')
})

</code></pre>