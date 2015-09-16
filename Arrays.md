Arrays in contrast to collections are single value where a specific element (i.e. 0) has to be displayed/edited. Collection handling works with arbitrary sizes while with arrays the number of elements is known.

# Array filling
If you want to fill an array of values (i.e. a date range _{ closeDate: [ "from", "to"] }_ ) you can use a pattern like this:

```html
<input name="data.closeDate" data-array="0" class="array date dateFilter"/>-<input name="data.closeDate" data-array="1" class="array date dateFilter"/>
```
* data-array: defines the array index (starting with 0)
* class="array": marks the field as part of an array

date and dateFilter are optional formatting classes.

# Array element display
Displaying array values is similar to the form:

```html
<span class="field array" data-array="0">actions.param</span>
```
* data-array: defines the array index (starting with 0)
* class="array": marks the field as part of an array

Note: if the array index does not exist, the span will stay empty