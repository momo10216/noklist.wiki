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
- textarea (not yet released): Text (multiple lines) entry. Parameter 1: Amount of rows, Parameter 2: Amount of columns.

### Example of a column configuration
    TextCol=text
    DateCol=date
    RangeCol=range(1,9,2)
    TextareaCol=textarea(5,40)
    SelectCol=select(Option 1,Option 2,Option 3,Option 4)

## Tab "List"
- Columns display
- Sort column
- Sort direction
- Detail link column
- Show header
- Table width
- Center table
- Border type
- Cell padding
- Pre text
- Post text