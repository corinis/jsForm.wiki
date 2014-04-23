Some formatting patterns that occur fairly often:

# boolean handling
You can always use a checkbox, but it is often nices to use a combo box:

    <label><span>Enabled</span>
    	<select name="data.enabled" class="bool">
    		<option value="true">yes</option><option value="false">no</option>
    	</select>
    </label>

# default value for collections
When adding a new collection using the collection controls, you might want to set some default values. This is best accomblished by using the "addCollection" event.

For example we have a colleciton named "tasks" with a select box that shows some values (open/closed) we simply add a handler to it:

	<tbody class="collection" id="taskList" data-field="data.tasks">
		<tr><td>
			<select name="tasks.state">
				<option value="open">Open</option>
				<option value="closed">Closed</option>
			</select>
		</td></tr>
	</tbody>

And based on this we can add the following code:

	$("#taskList").on("addCollection", function(ev, line, pojo) {
		$("select[name='tasks.state']").val("open");
	});
