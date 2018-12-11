The elRepeat is a far more complicated control, that manages the definition of a grid with rows, columns, a header and footer row.

![](https://github.com/kwantu/platformconfiguration/blob/master/elRepeat.png)

The repeat configuration has two core elements, the definition section (repeatDef) and the details section (repeatColumn).

## Definition: repeatDef

![](https://github.com/kwantu/platformconfiguration/blob/master/repeatDef.png)

The definition section manages the overall behaviour of the grid, what is allowed etc.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| Addrows | userAdd | This specifies that there will be a user button, and that the user may add a row to the grid clicking the button |Additional values are the minimum and maximum number of rows, If a row may be deleted, and labels for the buttons |
|  | autoload      | The rows are added automatically based on the values provided. These are one of the following: | (i) blank lines, (ii) a taxonomy, (iii) periods (such as quarters between a start and end date), (iv) a reference to another SDO, adding the same lines in another repeat or (v) Provision for a search adding a row for each returned value |
| HeaderRow |  | A header row is displayed | |
| DataRows |  | Data rows are displayed | |
| SummaryRow |  | A summary row is displayed | |
| Columns |  | Columns are displayed | |
| Heading |  | A heading is displayed | |
| KeyValue |  | Pointer to the field in the grid that contains the key values |This is by default a sequence number that is added automatically |

## Details: repeatColumn

![](https://github.com/kwantu/platformconfiguration/blob/master/repeatColumn.png)

The repeat column defines each column in the grid one by one, ordered by the seq attribute. Optionally, the width of the column can be specified as a percentage. Within the column, there are three basic tags, each which acts as a container for other elements.

| Tag        | Attributes / Sub-elements           | Function  | Notes  |
| :------------- |:-------------| :-----|:-----|
| repeatHeader | LabelsFromData | Yes/No |If Yes, then the header row is populated with the label from the elements in the data row definition. |
|  | Span      | Default 1 | Ability to group columns together for specific columns |
| | One of Label | Specify a label for the column directly as a label | |
| | ElField | Specify a field to capture data in the header row | |
| repeatData | Span | Default 1 | Ability to group columns together for specific columns|
| | ElField/elSelect/elRepeat | The elements to show in the data grid cell | |
| repeatSummary | ElField | Specify a field to capture  / show data in the summary row | This will usually be calculated data|

# Taxonomies

In certain instances taxonomies must be specified and maintained globally to ensure consistency of data. However, in other instances this makes no sense, and provision should be made for taxonomies to be specified on an application level, or even at a community or a community-adopted application level.

To accommodate this, each DO refers to a taxonomy only. This may be inherited from the global taxonomy library, or may be specified when configuring the application. Or it may be deferred to a taxonomy specified by the community that adopts the application.

In order to achieve the above, a fairly fixed structure is defined for taxonomies, and they are stored as data objects in the config bucket referenced by their UUID. There are the following scenarios:

1. The definer of a DO may define a taxonomy and define that this taxonomy only may be used for the DO. In this case the taxonomy will be managed as a global taxonomy by the data registry. An example is a specific age breakdown that needs to be used by all users of the DO to ensure consistency of data.
2. The definer of an application may specify a taxonomy that is required at the application level. In this case the taxonomy is specified by the application, and not directly in the data registry. All adopters of the application will adopt the taxonomy with the application and use it accordingly. An example of such a taxonomy would be one in which some application specific calculation of a result is dependent on the taxonomy for instance. eg. Rating of satisfaction for a particular activity that might not apply to other applications.
3. The community adopting applications may want to specify their own taxonomy, that defines the regions in which they are working that is specific to the community.

The community includes a taxonomy mapping file that maps the taxonomy id in the DO configuration to the actual taxonomy that needs to be used. In that mapping file the scope for change at the application or community level may be specified.

