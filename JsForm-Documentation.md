jsForm works as a jQuery plugin and allows basically any type of container to be converted to a jsForm.

# jsForm(config)

Constructor with the (optional) config object:
```javascript
$("#myForm").jsForm({
	data: myDataObject,
	prefix: "customPrefix"
})
```

Note: the default prefix is "data" all fields are accessed through html using the prefix and
	using dot-notation (i.e. prefix.field.value). It is NOT possible to reference into collections
	use javascript for that.

# jsForm("get")
Deserialize the object based on the form and returns the new object. This will analyze any
fields matching the given prefix and update the existing data object.

```javascript
alert(JSON.stringify($("#details").jsForm("get"), null, " "));
```

# jsForm("clear")
Calling this will clear the given form.

```javascript
$("#clear").click(functin(){
	$("#details").jsForm("clear");
});
```

# jsForm("fill", data)
Fill the form based on a given data object. This will clear all fields before fillung and will call a revalidation of all fields.

```javascript
$("#reload").click(function(){
	// get updated data from the json
	$.getJSON('ajax/test.json', function(data) {
		$("#details").jsForm("fill", data);
	};
});
```

# jsform("equals", data)
Compare the current content/object of the jsForm with anotherobject. 


```javascript
$("#check").click(function(){
	$.getJSON('ajax/test.json', function(data) {
		if(!$("#details").jsForm("equals", data)) {
			alert("data is different!");
		} else {
			alert("data is still the same");
		}
	};
});
```