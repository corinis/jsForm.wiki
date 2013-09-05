jquery.tree
===========
A simple tree control that creates ul/li and adds expanding/collapsing functionality.

It is jquery-ui compatible (actually relies onit)

# Usage

## Dynamic filled
`
<div id="myTree"></div>
`

Javascript:
`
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
`