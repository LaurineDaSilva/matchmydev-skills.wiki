# Needs Analysis

## Data Dictionary

### Skill categories creation

|Conceptual Name | Generic Data Type | Management Rules |
|----------------|-------------------|------------------|
|Name            | TEXT              | required, alphanum, length [1, 100], unique for a given kind|
|Kind            | TEXT              | required, one of "Hard skills" or "Soft skills", default is "Select one kind"                 |
|Color           | TEXT              | required, color picker and input with pattern = Hex Color Code                 |

### Skills creation

|Conceptual Name | Generic Data Type | Management Rules |
|----------------|-------------------|------------------|
|Full name            | TEXT              | required, alphanum, length [1, 100]. Unique|
|Short name           | TEXT              | required, alphanum, length [1, 20]. Unique |
|Categories           | TEXT              | at least 1 required, either hard or soft skill|