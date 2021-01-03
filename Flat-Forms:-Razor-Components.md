# Razor Flat Forms Components

## FormDynamicEditComponent

| Parameter| Type | Description |
|--|--|--|
| TForm | Type | Type of form definition class |
| Id | int | Primary Key value of showing entity |
| ServiceParameters | object[] | List of parameters supplied to Filter Keys |
| ReadOnly| bool | All input controls read-only |
| ForDelete| bool | All input controls are read-only and show Delete button |
| ModelValueChanged| EventCallback<ValueChangedArgs> | Event, fired when Entity property is changed |
| ButtonClicked | EventCallback<ButtonClickedArgs> | Event, fired when custom Dialog Button is clicked |

# Inline Editing Components

## FormDetailsComponent

### Parameters

| Parameter| Declaration | Description |
|--|--|--|
| FormType | `public Type FormType { get; set; }` | Type of form definition class |
| FilterValue | `public int? FilterValue { get; set; }` | Value (if not null) by which framework filters records |
| ItemButtonClicked | `public EventCallback<ItemButtonClickedArgs> ItemButtonClicked { get; set; }` | Event that fired when User clicks a custom button |



## FormMasterDetailsComponent

### Parameters

| Parameter| Declaration | Description |
|--|--|--|
| FormType | `public Type FormType { get; set; }` | Type of form definition class |
| FilterValue | `public int? FilterValue { get; set; }` | Value (if not null) by which framework filters records |
| ItemButtonClicked | `public EventCallback<ItemButtonClickedArgs> ItemButtonClicked { get; set; }` | Event that fired when User clicks a custom button |
| EditingNow | `public bool EditingNow { get; set; }` | Shows form with empty master record in editing mode |

### Main Page: [Platz.SqlForms Flat Forms programming reference](/ProCodersPtyLtd/MasterDetailsDataEntry/wiki/Platz.SqlForms-Flat-Forms-programming-reference)
### Next Page: [Usage and Examples](/ProCodersPtyLtd/MasterDetailsDataEntry/wiki/Flat-Forms:-Usage-and-Examples)