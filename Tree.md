jquery.tree
===========
A simple tree control that creates ul/li and adds expanding/collapsing functionality.

It is jquery-ui compatible (actually relies on it)

# Usage

```html
    <script type="text/javascript" src="jquery.tree.js"></script>
    <link rel="stylesheet" type="text/css" href="jquery.tree.css" />
```

## Dynamic filled
```html
<div id="myTree"></div>
```

Javascript:
```javascript
var data ={
  name: "root",
  children: [
  {name: "child"},
  {name: "branch",
  children: [
    {name: "leaf"}
  ]}
  ]
}
$("#myTree").tree({
	open:true,
	data: data
});
```

# API

## tree(options)
```javascript
{
	/**
	 * automatically prepend icons
	 */
	autoIcon: false,
	/**
	 * levels to open (true=all, false=none, number: level)
	 */
	open: false,
	
	/**
	 * field 
	 */
	name: "name",
	title: null,
	children: "children",
	
	/**
	 * style
	 */
	active: "ui-state-active",
	hover: "ui-state-hover",
	
	
	/**
	 * the object used to fill/collect data
	 */
	data: null,
	
	/**
	 * callback function when a node is selected
	 */
	select: null
}
```