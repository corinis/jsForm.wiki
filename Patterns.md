Some formatting patterns that occur fairly often:

# Datatype

## boolean handling
You can always use a checkbox, but it is often nices to use a combo box:

    <label><span>Enabled</span>
    	<select name="data.enabled" class="bool">
    		<option value="true">yes</option><option value="false">no</option>
    	</select>
    </label>

