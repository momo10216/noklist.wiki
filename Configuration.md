# Configuration
You can add the NoK-List to a menu entry. There are multiple tabs where you can setup your configurations.

## Tab "Common"
- Columns: Define the amount and type of columns. One line for one column. Format liks like this 'column=type(parameter1,parameter2,..)'
- File: File where to store the data - be sure to have write access if you allow changes
- Allow changes: Should changes be allowed?
- Change access: Who is able to change the data?

### Column types and parameters
The following types are supported:
- text: Text (single line) entry. No parameters supported.
- date: Date entry. No parameters supported.
- range: Input number range: Parameter 1: Start value, Parameter 2: End value, Parameter 3: Increase Step value.
- select: Drop down selection. Parameters are used for value list.
- multiselect: Same as select but allows multiple choices which will be stored comma separated.
- textarea: Text (multiple lines) entry. Parameter 1: Amount of rows, Parameter 2: Amount of columns.
- htmlarea: HTML formated text. Parameter 1: Height in px or %, Parameter 2: Width in px or %, Parameter 3: Amount of rows, Parameter 4: Amount of columns.
- number: Number entry. No parameters supported.
- createby,updateby: ReadOnly field. Will set users name while inserting / updating a record. No parameters supported.
- createdate,updatedate: ReadOnly field. Will set the current timestamp while inserting / updating a record. No parameters supported.
- url: Like text. Will be displayed as link. Parameter 1: New window (0=no / 1=yes), Parameter 2: Linktext.
- boolean: Storing Yes/No values. No parameters supported.

### Example of a column configuration
    TextCol=text
    DateCol=date
    RangeCol=range(1,9,2)
    TextareaCol=textarea(5,40)
    SelectCol=select(Option 1,Option 2,Option 3,Option 4)

## Tab "List"
- Columns display: Define the columns and place to be used in the list.
- Sort column: Define the column which should be used for sorting.
- Sort direction: Define the sorting direction.
- Allow sort: Is it allowed for the visitor to manually sort?
- Detail link column: Define which column should be used for detail link. Leave it empty for no details.
- Show header: Should the column name be displayed or not? If not, no manual sorting possible.
- Table width: None=only use the needed space, percent=Use the percent of available space.
- Center table: Center the table?
- Border type: Define the border type to be used.
- Cell padding: define the cell padding size to be used.
- CSV export: Allow CSV export to the visitors?
- CSV import: Allow CSV import for the one who have change access?
- JSON export: Allow JSON export to the visitors?
- JSON-Link: Show JSON export link?
- Pre text: HTML text before the table.
- Post text: HTML text after the table.