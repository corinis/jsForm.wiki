# Validation

All validation functions act on entering a text. An invalid input will be marked with the css class "invalid", if everything is correct it will get the class "valid".

## mandatory
at least one non-whitespace character must be in the field
```html
<input class="mandatory" name="name"/>
```

Note: mandatory can also be mixed with some of the other validation controls.

## number
only allows number (can use autoclean to only allow correct input)

## date
you can set the date-format by use the "data-format=''" attribute (java style)

## regexp
do a regular expression check with the value in "data-regexp=''"

# Special Controls


## Rotating State Control

Also available on [stackoverflow](http://stackoverflow.com/questions/3101810/jquery-tristate-checkbox/15028391)

The control takes the json array in data-state-values for as many states as you want to rotate through:

    value: the value that will be entered in the input
    class: css class(es) that the new span will have
    title: an optional title that will be set in the created span

It basically creates a <span class="data-state-class + classOfState" title="titleOfState"> element and on click updates it by cacling through the given value list.

It even allows change through other means (i.e. setting the value of the input directly) and updates the "control" when the $("input").change(); event is triggered.

```html
<input type="text" class="rotatestate" value="true"
 data-state-style="cursor:pointer"
 data-state-class="ui-icon"
 data-state-values='[{"value":"true","class":"ui-icon-check","title":"title for true"},{"value":"false","class":"ui-icon-radio-off","title":"title for off"},{"value":"null","class":"ui-icon-cancel","title":"title for third state"}]'/>
```

