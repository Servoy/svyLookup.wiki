## Classes

<dl>
<dt><a href="#Lookup">Lookup</a></dt>
<dd></dd>
<dt><a href="#LookupField">LookupField</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#createLookup">createLookup(dataSource)</a> ⇒ <code><a href="#Lookup">Lookup</a></code></dt>
<dd><p>Creates a lookup object which can be used to show a pop-up form</p>
</dd>
</dl>

<a name="Lookup"></a>

## Lookup


* [Lookup](#Lookup)
    * [.addField(dataProvider)](#Lookup+addField) ⇒ [<code>LookupField</code>](#LookupField)
    * [.getDataSource()](#Lookup+getDataSource) ⇒ <code>String</code>
    * [.getField(index)](#Lookup+getField) ⇒ [<code>LookupField</code>](#LookupField)
    * [.getFieldCount()](#Lookup+getFieldCount) ⇒ <code>Number</code>
    * [.removeField(index)](#Lookup+removeField)
    * [.showPopUp(callback, target, [width], [height], [initialValue])](#Lookup+showPopUp)
    * [new Lookup(datasource)](#new_Lookup_new)


* * *

<a name="Lookup+addField"></a>

### lookup.addField(dataProvider) ⇒ [<code>LookupField</code>](#LookupField)
Adds a field to the lookup object



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="Lookup+getDataSource"></a>

### lookup.getDataSource() ⇒ <code>String</code>
Gets the data source for this Lookup object



* * *

<a name="Lookup+getField"></a>

### lookup.getField(index) ⇒ [<code>LookupField</code>](#LookupField)
Gets the field at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="Lookup+getFieldCount"></a>

### lookup.getFieldCount() ⇒ <code>Number</code>
Gets the number of fields in the lookup object



* * *

<a name="Lookup+removeField"></a>

### lookup.removeField(index)
Removes a field at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="Lookup+showPopUp"></a>

### lookup.showPopUp(callback, target, [width], [height], [initialValue])
Shows the lookup


**Suppresswarnings(wrongparameters)**: Fixes illegitmate warning  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the lookup. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the lookup. Optional. Default is implementation-specifc. |
| [initialValue] | <code>String</code> | And initial value to show in the search |


* * *

<a name="new_Lookup_new"></a>

### new Lookup(datasource)


| Param | Type |
| --- | --- |
| datasource | <code>String</code> | 


* * *

<a name="LookupField"></a>

## LookupField


* [LookupField](#LookupField)
    * [.getDataProvider()](#LookupField+getDataProvider) ⇒ <code>String</code>
    * [.getFormat()](#LookupField+getFormat) ⇒ <code>String</code>
    * [.getTitleText()](#LookupField+getTitleText) ⇒ <code>String</code>
    * [.getValueListName()](#LookupField+getValueListName) ⇒ <code>String</code>
    * [.isSearchable()](#LookupField+isSearchable) ⇒ <code>Boolean</code>
    * [.isVisible()](#LookupField+isVisible) ⇒ <code>Boolean</code>
    * [.setFormat(f)](#LookupField+setFormat) ⇒ [<code>LookupField</code>](#LookupField)
    * [.setSearchable(b)](#LookupField+setSearchable) ⇒ [<code>LookupField</code>](#LookupField)
    * [.setTitleText(txt)](#LookupField+setTitleText) ⇒ [<code>LookupField</code>](#LookupField)
    * [.setVisible(b)](#LookupField+setVisible) ⇒ [<code>LookupField</code>](#LookupField)
    * [.setvalueListName(vl)](#LookupField+setvalueListName) ⇒ [<code>LookupField</code>](#LookupField)
    * [new LookupField(lookup, dataProvider)](#new_LookupField_new)


* * *

<a name="LookupField+getDataProvider"></a>

### lookupField.getDataProvider() ⇒ <code>String</code>
Gets the data provider for this field



* * *

<a name="LookupField+getFormat"></a>

### lookupField.getFormat() ⇒ <code>String</code>
Gets the display format for this field;



* * *

<a name="LookupField+getTitleText"></a>

### lookupField.getTitleText() ⇒ <code>String</code>
Gets the display text for this field



* * *

<a name="LookupField+getValueListName"></a>

### lookupField.getValueListName() ⇒ <code>String</code>
Gets the value list name for this field



* * *

<a name="LookupField+isSearchable"></a>

### lookupField.isSearchable() ⇒ <code>Boolean</code>
Gets the searchability of this field



* * *

<a name="LookupField+isVisible"></a>

### lookupField.isVisible() ⇒ <code>Boolean</code>
Indicates if this field should be displayed



* * *

<a name="LookupField+setFormat"></a>

### lookupField.setFormat(f) ⇒ [<code>LookupField</code>](#LookupField)
Sets the display format for this field



| Param | Type |
| --- | --- |
| f | <code>String</code> | 


* * *

<a name="LookupField+setSearchable"></a>

### lookupField.setSearchable(b) ⇒ [<code>LookupField</code>](#LookupField)
Indicates if this field is searchable



| Param | Type | Description |
| --- | --- | --- |
| b | <code>Boolean</code> | True to make searchable. False to make display-only |


* * *

<a name="LookupField+setTitleText"></a>

### lookupField.setTitleText(txt) ⇒ [<code>LookupField</code>](#LookupField)
Sets the display text for this field



| Param | Type |
| --- | --- |
| txt | <code>String</code> | 


* * *

<a name="LookupField+setVisible"></a>

### lookupField.setVisible(b) ⇒ [<code>LookupField</code>](#LookupField)
Sets this field's visibility in the lookup form



| Param | Type |
| --- | --- |
| b | <code>Boolean</code> | 


* * *

<a name="LookupField+setvalueListName"></a>

### lookupField.setvalueListName(vl) ⇒ [<code>LookupField</code>](#LookupField)
Sets the valuelist to use to display this field



| Param | Type |
| --- | --- |
| vl | <code>String</code> | 


* * *

<a name="new_LookupField_new"></a>

### new LookupField(lookup, dataProvider)


| Param | Type |
| --- | --- |
| lookup | [<code>Lookup</code>](#Lookup) | 
| dataProvider |  | 


* * *

<a name="createLookup"></a>

## createLookup(dataSource) ⇒ [<code>Lookup</code>](#Lookup)
Creates a lookup object which can be used to show a pop-up form



| Param | Type | Description |
| --- | --- | --- |
| dataSource | <code>String</code> \| <code>JSFoundSet</code> \| <code>JSRecord</code> | The data source to lookup |


* * *

<a name="createLookup..ds"></a>

### createLookup~ds : <code>String</code>


* * *

