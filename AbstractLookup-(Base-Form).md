## AbstractLookup

Provides base form implementation of a lookup form. In general, direct use of this form is not needed.
But developers can subclass this form to create a custom implementation.

## Members

<dl>
<dt><a href="#lookup">lookup</a> : <code>scopes.svyLookup.Lookup</code></dt>
<dd><p>The lookup object used by this lokup form</p>
</dd>
<dt><a href="#searchText">searchText</a> : <code>String</code></dt>
<dd><p>User input for text searching</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#dismiss">dismiss()</a></dt>
<dd><p>Dismisses the popup</p>
</dd>
<dt><a href="#newInstance">newInstance(lookupObj)</a> ⇒ <code>RuntimeForm.&lt;AbstractLookup&gt;</code></dt>
<dd></dd>
<dt><a href="#onCreateInstance">onCreateInstance(jsForm, lookupObj)</a></dt>
<dd><p>Hook for sub form(s) to implement specific sol model additions</p>
</dd>
<dt><a href="#onSelect">onSelect()</a></dt>
<dd><p>Callback when item is selected</p>
</dd>
<dt><a href="#search">search()</a></dt>
<dd><p>Runs the search. Loads records in the foundset.</p>
</dd>
<dt><a href="#showPopUp">showPopUp(callback, target, [width], [height], [initialValue])</a></dt>
<dd><p>Shows this form as pop-up, returns selection in callback</p>
</dd>
</dl>

<a name="dismiss"></a>

## dismiss()
Dismisses the popup



* * *

<a name="newInstance"></a>

## newInstance(lookupObj) ⇒ <code>RuntimeForm.&lt;AbstractLookup&gt;</code>


| Param | Type |
| --- | --- |
| lookupObj | <code>scopes.svyLookup.Lookup</code> | 


* * *

<a name="newInstance..form"></a>

### newInstance~form : <code>RuntimeForm.&lt;AbstractLookup&gt;</code>


* * *

<a name="onCreateInstance"></a>

## onCreateInstance(jsForm, lookupObj)
Hook for sub form(s) to implement specific sol model additions



| Param | Type |
| --- | --- |
| jsForm | <code>JSForm</code> | 
| lookupObj | <code>scopes.svyLookup.Lookup</code> | 


* * *

<a name="onSelect"></a>

## onSelect()
Callback when item is selected



* * *

<a name="search"></a>

## search()
Runs the search. Loads records in the foundset.



* * *

<a name="showPopUp"></a>

## showPopUp(callback, target, [width], [height], [initialValue])
Shows this form as pop-up, returns selection in callback



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that is called when selection happens |
| target | <code>RuntimeComponent</code> | The component which will be shown |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [initialValue] | <code>String</code> | Initial value in search. Optional. Default is empty. |


* * *

<a name="lookup"></a>

## lookup : <code>scopes.svyLookup.Lookup</code>
The lookup object used by this lokup form



* * *

<a name="searchText"></a>

## searchText : <code>String</code>
User input for text searching



* * *

