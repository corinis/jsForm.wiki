# Form Fields
The name attribute is used for matching the object structure.

Following form fields are supported:
* input type="text"
* input type="checkbox"
* input type="password"
* textarea
* select
* input type="file" class="blob": blobs will be converted to base64 
	encoded strings and added to the object. make sure to annotate
	the input with class="blob". This only works for current browsers
	(so no IE<10!)

## Special css classes

| css class     | Description                                |
| ------------- |:------------------------------------------|
| number        | will be converted to a number in json      |
| integer       | will be converted to a number in json      |
| percent       | the number in the input will be treated as as percentage. When displaying the actual number shown is the saved number*100: shown: 30 -> saved 0.3      |
| emptynull     | whitespace/empty will be a "null" in json  |
| array         | used with data-array="0" to allow creating simple arrays    |
| blob          | used with type="file" - in json: base64    |
| jsobject      | this means the input actually contains a jsobject (in data.pojo). it will be used as-is. |
| object        | uses the pattern in data-display or the render function in data-render to render the input field based on the object. On get jsForm will retrieve the $(this).data("pojo") object instead of looking at the value. In addition you set a data-processor name that will look for a processor before filling the field (see configuration options) - the processor can also be applied directly in the jquery data().processor value. you can add hidden inputs with the object class as well and they will be filled |
| transient     | use this to ignore the value when calling get |
| bool          | used for select boxes when holding a boolean value |
| conditional   | allows hiding dom elements based on the fields defined in data-show/data-hide |

You can also add date and number formatting and internationalization - see https://github.com/corinis/jsForm/wiki/Controls for more information,

# Display
You can also just display any data by using an element with the class="field":
* <span class="field">prefix.field</span>

Note: the matching is in the content of the field. A name attribute will not work!

# Collections
A collection can contain either primitives (i.e. String, Number) or whole object structures. These have to be handled in the ui and the data structures.

A collection needs two tags: a wrapper with the collection marker, and a container that is used as template.

```html
<div class="collection" data-field="data.links"> <!-- the wrapper -->
	<div> <!--the container -->
		... stuff to be repeated for each element of the collection ...
		<input name="links.name"/>
	</div>
</div>

<div class="collection" data-field="data.simplearray"> <!-- the wrapper for a simple array field -->
	<div>
		<span class="field">simplearray.$idx</span>
		<input name="simplearray."/> <!-- since there are no "fields" in a simple type - just reference without a real name (stop at .) -->
	</div>
</div>
```

Note: it does not matter what kind of tags are used for wrapper/container. It can be ul/li, tbody/tr, div/span. 

**IMPORTANT: If you want to get data edited within a collection you must make sure that there is only ONE DIRECT CHILD after the collection, otherwise JsForm cannot generate the correct object structure.**

## Collection Sorting

| attributes    | Description                                                 |
| ------------- |:-----------------------------------------------------------:|
| data-sort     | die name of the field to use for sorting                    |
| data-sorttype | the type. default is Number [number,alpha,alphainsensitiv]  |
| data-sortdesc | add this tosort descending instead of ascending       |

```html
<div class="collection sort" data-field="data.groups" data-sort="priority" data-sorttype="number">
<fieldset>
	<legend>Group: <span class="field">groups.name</span></legend>
</fieldset>
</div>
```

Note: you can have controls to change the sorting. These work only if sorttype=Number and if it is sorted ascending because it will automatically overwrite the given sort-field with an ascending position value (1st element=0)

## Special fieldnames

You can show the "index" of each entry within a collection by using [nameOfCollection].$idx:

```html
<div class="collection sort" data-field="data.groups">
     <div>Group <span class="field">groups.$idx</span>: <span class="field">groups.name</span></div>
</div>
```

## Collection Editing

You can add simple controls for modifying the collection (adding/removing elements). This is accomplished by adding 
specific classes to tags within the collection:

```html
<table>
<tbody class="collection" data-field="data.links"> <!-- the wrapper -->
	<tr> <!--the container -->
		<td><input name="links.href"/></td>
		<td><span class="ui-icon ui-icon-trash delete"></span></td> <!-- class="delete" this control will delete the row -->
	</tr>
</tbody>
</table>
<span class="ui-icon ui-icon-plusthick add" data-field="data.links"></span> <!-- class="add" this control will create a new empty row -->
```

**If you omit the "tbody" and add the collection directly in the table, it will not work in i.e. firefox, because firefox automatically adds the tbody element!**

### Initial Values
you might want to have initial values to prefilll a new collection entry. To do this you can set the data-prefill attribute:

```html
...
	<tbody class="collection" data-field="data.tasks" data-prefill='{"state":"open"}'>
...
```

You can also use javascript to set the prefill data attribute or even have a function call:

```html
	<tbody class="collection" data-field="data.tasks" id="taskCollection">
```
```javascript
$("#taskCollection").data().prefill = function(obj, $line) {
	obj.state = 'open';
	obj.dueDate = new Date().getTime() + 24*3600*1000;  // close by tomorrow
}
```

### Collection Controls

* class="delete": any element with this class within the container will get a click event that removes the current element. 
* class="add" data-field="data.collection": any element OUTSIDE of the wrapper with the class add will act as a trigger 
	for adding a new element
* class="sortUp": only available in sortable collection with type=number. This will move the current entry up.
* class="sortDown": only available in sortable collection with type=number. This will move the current entry down.


```javascript
$(".collection").on("deleteCollection", function(ev, line, data) {
	// additional code when removing an element in the collection
	alert("deleted: " + data.href);
});

$(".collection").on("addCollection", function(ev, line, data) {
   // additional code when add an element to the collection, i.e. init the data
   data.href = "http://www.example.com";
   data.name = "unknown";
   $(line).find("input[name='title']").autcomplete();
});

$(".collection").on("postAddCollection", function(ev, line, data) {
   // do something after an element has been rendered
   $(line).find("input[name='title']").focus();
});

```

### Collection sorting
You can use drag'n drop using http://jqueryui.com/sortable/ . To enable this simply add "sortable" to the collection element:

```html
<div class="collection sort sortable" data-field="data.groups" data-sort="priority" data-sortable='{"placeholder":"ui-state-highlight"}'>
<fieldset>
	<legend>Group: <span class="field">groups.name</span></legend>
</fieldset>
</div>
```

Note: The options for the sortable controll will be read from the "data-reorder" element. 

## Collection Selection (i.e. autocomplete)
Quite often you do not simply want to create a new element within a collection, but rather have an autocomplete control that allows to select an element from the database which you want to add.

This can be accomplished by using the "insert" control and events:

```html
<table>
<tbody class="collection" data-field="data.users">
	<tr>
		<td><span class="ui-icon ui-icon-minusthick delete"></span></td>
		<td>
			<span class="field">users.userName</span>
		</td>
	</tr>
</tbody>
</table>
<div class="button insertAction" data-field="data.users" style="float:right"><span class="ui-icon ui-icon-pencil"></span></div>
Add: <input id="userSelectionAutcomplete" class="insert" data-field="data.users"/>
```

The logic behind this control is similar to the normal collection. In this case the collection template (the "tr") will be filled with the data object returned by the autocomplete. The autocomplete itself is just the standard jquery ui [autocomplete](http://jqueryui.com/autocomplete/) which will trigger a predefined event:

```javascript
$("#userSelectionAutcomplete").autocomplete({
	source: function( request, response ) {
		$.ajax({
			url: "../ajax/findUser" ,
			dataType: "json",
			type: "POST",
			contentType: "application/x-www-form-urlencoded; charset=UTF-8",
			data: "q=" + encodeURIComponent(request.term),
			success: function( data ) {
				// set a custom response object based on the json array
				response( $.map( data, function( item ) {
					return !item?null:{
						label: item.userName,
						value: item
					};
				}));
			}
		});
	},
	minLength: 2,
	select: function( event, ui ) {
		// trigger the form insert functionality
		$(this).trigger("insert", [ui.item.value]);
		// reset value
		$(this).val("");
		return false;
	}	
});
```
The rest is handled by the form framework. It will create a new duplicate of the template (in this case a new 'tr'), fill it with data from the selected object and make sure it is serialized with all data in the final object. You can even use input fields to modify fields on the selected element.

## Conditional
Conditionals allow to hide parts of a form depending if a field exist (exists means non-null, for number > 0, and if boolean non-false).

This can be done by setting the clas conditional and specifying the fields to check in the data-show (meaning: show the dom element if any of the given fields exist) or data-hide (meaning: hide if any of the fields exists).
```html
  <input type="checkbox" name="data.active"/> activate Age<br/>
  <div class="conditional" data-show="data.active">
		Age: <input name="data.age" class="number"/><br/>
  </div>
```

Note: this also works "life"

### custom conditions

For some thge defualt condition will not suffice, so you can specify a callback function passed in the options and referenced through the data-eval:

```html
  <div class="conditional" data-eval="myCustomCondition">
		Age: <input name="data.age" class="number"/><br/>
  </div>
```

And the script:

```javascript
$("form").jsForm({
   conditionals: {
     /**
      * @param ele {jQuery(dom)} the html element the condition is applied for
      * @param data {object} the data object
      */
     myCustomCondition: function(ele, data) {
      if(data.id)
        ele.show();
       else
        else.hide();
     }
   }
});
```

Note: when working like this, you have to manually evaluate or specify the fields you want to work with. the dat aobject isthe WHOLE data object passed to the fill method

## Object Handling

### Object from Checkbox
If you want to set an object in a checkbox simply add a data-obj attribute with the json you want instead of the value. 

```html
<input class="object" type="checkbox" data-key="id" name="data.group" data-obj='{"id":1,"name":"test1"}'/>test1
```

The **data-key** attribute gives the name of the "key" attribute to use. If not given, jsForm assumes "id".

### Object from Selectbox

Sometimes you want to select an existing object from a select box (i.e. selecting a group object for a user).

To accomplish this you need to pre-process the select options and append a pojo-data object. This will then be used in the resulting object:

```html
<select class="object" data-key="id" name="data.group">
  <option data-obj='{"id":1,"name":"test1"}'>test1</option>
  <option data-obj='{"id":2,"name":"test2"}'>test2</option>
</select>
```
The **data-key** attribute gives the name of the "key" attribute to use. If not given, jsForm assumes "id".

Note: You can also create the options via ajax. In this case the information is in the html (i.e. prerendered using php)

### Array filling
If you want to fill an array of values (i.e. a date range _{ closeDate: [ "from", "to"] }_ ) you can use a pattern like this:

```html
<input name="data.closeDate" data-array="0" class="array date dateFilter"/>-<input name="data.closeDate" data-array="1" class="array date dateFilter"/>
```
* data-array: defines the array index (starting with 0)
* class="array": marks the field as part of an array

date and dateFilter are optional formatting classes.

### Single object in input field
It is also possible to fill just a single input field with data from a complex object. This is especially useful, when you have a sub-object and want to select/change it using i.e. an autocomplete control.

To display the data you need to use class="object":

```html
<input class="object" data-display="id, ': ', name, ' (', group.name, ')'" name="data.owner"/>
```
The data-display provides the "skin" for displaying the object. It is just a list of comma seperated fields. Each field can either be a string, or a reference to the object. For string you can use single or double quotes (so you can escape one with the other).

When retrieving the original object, the field will be replaced with the data().pojo element of the input.

So if you want to delete the object on the field, just clear the pojo data:
```javascript
 $("clear").click(function() {
   $("input[name='data.owner']").data().pojo = null;
 });
```

### Custom formatting in input field

Instead of using the default display method, you can also use your own (i.e. to print the whole json object as string for editing):

```html
<textarea class="object" name="objects." ></textarea>
```

When serializing jsForm will add the class "POJO" and the data field "pojo" to the field. When deserializing it back to an object, the content of the textarea is ignored, and only the pojo is used. this way you can attach a handler and change the "json" object:

```javascript
   $("textarea.object[name='objects.']").on("fill", function(){
    	// fill will be triggered after the content has been inserted - this way we can override that
        $(this).val(JSON.stringify($(this).data("pojo")));
    });
    
    // update the pojo with the "json" content
    $("textarea.object[name='objects.']").keyup(function(){
    	try {
    		$(this).data().pojo = JSON.parse($(this).val());
    		// json is fine
    		$(this).css("border", "2px solid green");
    		$(this).attr("title", "JSON ok");
    	} catch (ex) {
    		// error in json (add a title field with the error)
    		$(this).css("border", "2px solid red");
    		$(this).attr("title", ex);
    	}
    });
```
