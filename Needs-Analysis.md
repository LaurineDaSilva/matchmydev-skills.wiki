# Needs Analysis

## Data Dictionary

### Skill categories

|Conceptual Name | Generic Data Type | Management Rules |
|----------------|-------------------|------------------|
|Name            | TEXT              | required, alphanum, length [1, 100], Unique for a given kind|
|Kind            | TEXT              | required, one of "Hard skills" or "Soft skills", default is "Select one kind"                 |
|Color           | TEXT              | required, color picker and input with pattern = Hex Color Code                 |