```
<script src="lodash.min.js"></script>
<script src="jquery.min.js"></script>
<script src="react.js"></script>
<script src="react-dom.js"></script>
<script src="js/three.min.js"></script>

http://threejs.org/docs/index.html#Manual/Introduction/Creating_a_scene
<div id="objectprops">
	<div id="posx"></div>
	<div id="posy"></div>
	<div id="posz"></div>
</div>

<script>
var App = React.createClass({
	onNameInput:function(syntheticEvent) {
		_.set(this.props.obj, this.props.params, syntheticEvent.target.value);
  	},
  	render: function() {
	    	return React.createElement("input", {
			type: "text",
			placeholder: 'Name',
			onInput:this.onNameInput,
			value:_.get(this.props.obj, this.props.params)
			});
		  }
	});
		
	ReactDOM.render(React.createElement(App,{obj:cube,params:'position.x'}), document.getElementById('posx'));
	ReactDOM.render(React.createElement(App,{obj:cube,params:'position.y'}), document.getElementById('posy'));
	ReactDOM.render(React.createElement(App,{obj:cube,params:'position.z'}), document.getElementById('posz'));
<script>
```