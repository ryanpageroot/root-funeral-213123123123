# Root Schema Form Guide Summary

---

## 1. Schema Overview

- **Schema Type**: The schema defines an array of objects, each describing a UI form component.
- **Component Model**: Each object represents a component (field or display element) with configurable properties.
- **Structure**: Components use required and optional fields to control data binding, display, validation, and grouping.
- **Purpose**: Used for building both quote and application schemas; application schemas extend quote schemas, not replace.

---

## 2. Critical Rules

- **Key Naming**
  - Keys must use snake_case — never periods.
  - Example: `"key": "spouse_first_name"` (not `"spouse.first_name"`).

- **Currency Values**
  - Must always use cents (integer).
  - Example: R123.45 → `12345`

- **outputPath**
  - Must match data object structure ("object.field").
  - Final segment should match the key name, unless duplicate keys.
  - For list items, outputPath reflects the parent path.

- **List Components**
  - Always add `"outputPathList": "<list_path>"` (REQUIRED).
  - Always include `"maxNumber"` (REQUIRED, default: 20).
  - Nested lists follow the same structure inside a parent list's `"components"`.

- **Schema Format**
  - The root schema is always an array of objects (components).

---

## 3. Available Component Types

Below, for every type include: `type`, required/optional properties, and example.

---

### **a. section-header**

- Display: Heading separator (no data).
- **Props:**
  - label (string, required)
  - props (object, optional: headingTag, fontWeight, indexNumber)
- *Example:*
```json
{
  "type": "section-header",
  "key": "main_section",
  "label": "Main Details",
  "props": {
    "headingTag": "h5",
    "fontWeight": "bold"
  }
}
```

---

### **b. text**

- Input: Single-line text input.
- **Props:**
  - key (required), label (required), outputPath (required)
  - props (placeholder optional)
  - validators (optional)
- *Example:*
```json
{
  "type": "text",
  "key": "first_name",
  "label": "First Name *",
  "outputPath": "applicant.first_name",
  "validators": [{"validation": {"type": "required"}}]
}
```

---

### **c. number**

- Input: Numeric input.
- **Props:**
  - key, label, outputPath (required)
  - props (placeholder, decimal, numberAsString optional)
  - validators (optional)
- *Example:*
```json
{
  "type": "number",
  "key": "age",
  "label": "Age *",
  "outputPath": "applicant.age",
  "validators": [
    {"validation": {"type": "required"}},
    {"validation": {"type": "greaterThanNumber", "min": 18}},
    {"validation": {"type": "lessThanNumber", "max": 100}}
  ]
}
```

---

### **d. currency**

- Input: Currency field (in cents).
- **Props:**
  - key, label, outputPath (required)
  - props (prefix optional)
  - validators (optional)
- *Example:*
```json
{
  "type": "currency",
  "key": "cover_amount",
  "label": "Cover Amount *",
  "props": {"prefix": "R"},
  "outputPath": "cover_amount",
  "validators": [
    {"validation": {"type": "required"}},
    {"validation": {"type": "greaterThanCurrency", "min": 10000}}
  ]
}
```

---

### **e. select**

- Input: Dropdown select.
- **Props:**
  - key, label, options (required)
  - outputPath (required)
  - validators (optional)
- *Example:*
```json
{
  "type": "select",
  "key": "gender",
  "label": "Gender",
  "options": [
    {"label": "Male", "value": "male"},
    {"label": "Female", "value": "female"}
  ],
  "outputPath": "applicant.gender"
}
```

---

### **f. radio, radio-button**

- Input: Single-select radio group.
- **Props:**
  - key, label, options (array), outputPath
- *Example:*
```json
{
  "type": "radio",
  "key": "membership_type",
  "label": "Membership",
  "options": [
    {"label": "Gold", "value": "gold"},
    {"label": "Silver", "value": "silver"}
  ],
  "outputPath": "member.membership_type"
}
```

---

### **g. checkbox**

- Input: Boolean single checkbox.
- **Props:**
  - key, label (required), outputPath (required)
  - defaultValue (optional), validators (optional)
- *Example:*
```json
{
  "type": "checkbox",
  "key": "spouse_included",
  "label": "Include spouse",
  "outputPath": "spouse_included",
  "validators": [{"validation": {"type": "required"}}],
  "defaultValue": false
}
```

---

### **h. multiple-checkbox**

- Input: Multi-select checkbox group.
- **Props:**
  - key, label, options (required)
  - outputPath, defaultValue (optional)
- *Example:*
```json
{
  "type": "multiple-checkbox",
  "key": "features",
  "label": "Select features",
  "options": [
    {"label": "Waterproof", "value": "waterproof"},
    {"label": "Fireproof", "value": "fireproof"}
  ],
  "outputPath": "item.features"
}
```

---

### **i. checkbox-button**

- Input: Yes/No style button set (two options).
- **Props:**
  - key, label, options (array of two: label and boolean value)
  - outputPath
- *Example:*
```json
{
  "type": "checkbox-button",
  "key": "accept_terms",
  "label": "Accept Terms",
  "options": [
    {"label": "Yes", "value": true},
    {"label": "No", "value": false}
  ],
  "outputPath": "accept_terms"
}
```

---

### **j. date-picker**

- Input: Date selector.
- **Props:**
  - key, label, outputPath (required)
  - validators (optional)
- *Example:*
```json
{
  "type": "date-picker",
  "key": "date_of_birth",
  "label": "Date of Birth",
  "outputPath": "applicant.date_of_birth"
}
```

---

### **k. cellphone**

- Input: Phone number.
- **Props:**
  - key, label, outputPath, validators (optional)
- *Example:*
```json
{
  "type": "cellphone",
  "key": "phone",
  "label": "Mobile Number",
  "outputPath": "contact.phone"
}
```

---

### **l. paragraph**

- Display: Informative text, no input.
- **Props:**
  - key, label (required), props (optional: fontWeight)
- *Example:*
```json
{
  "type": "paragraph",
  "key": "info_paragraph",
  "label": "Please read these instructions carefully.",
  "props": {"fontWeight": "normal"}
}
```

---

### **m. country**

- Input: Country select.
- **Props:**
  - key, label, outputPath, options (list of countries or custom set)
- *Example:*
```json
{
  "type": "country",
  "key": "residence_country",
  "label": "Country of Residence",
  "outputPath": "user.country"
}
```

---

### **n. list**

- Repeating group of sub-components.
- **Props:**
  - type, label, maxNumber (default 20), outputPathList (required), components (required), props (addButtonLabel/removeButtonLabel etc., optional)
- *Example:*
```json
{
  "type": "list",
  "label": "Dependents",
  "outputPathList": "dependents",
  "maxNumber": 10,
  "props": {
    "addButtonLabel": "Add dependent"
  },
  "components": [
    {
      "type": "text",
      "key": "dependent_name",
      "label": "Name *",
      "outputPath": "dependents.name",
      "validators": [{"validation": {"type": "required"}}]
    },
    {
      "type": "number",
      "key": "dependent_age",
      "label": "Age",
      "outputPath": "dependents.age"
    }
  ]
}
```

---

### **o. blank-space, horizontal-line**

- Display: Layout/composer components.
- **Props:**
  - key (optional), label (optional)
- *Example:*
```json
{
  "type": "horizontal-line",
  "key": "separator_line"
}
```

---

### **p. object**
- Used for grouping logic or custom model binding, rarely required directly.

---

## 4. Validators Reference

Only these validators are permitted.

| Type (string)              | Additional params | Example                                                          |
|----------------------------|-------------------|------------------------------------------------------------------|
| za_id                      | none              | `{"validation": {"type": "za_id"}}`                              |
| email                      | none              | `{"validation": {"type": "email"}}`                              |
| greaterThanNumber          | min (int)         | `{"validation": {"type": "greaterThanNumber","min":18}}`         |
| greaterThanEqualsToNumber  | min (int)         | `{"validation": {"type": "greaterThanEqualsToNumber","min":18}}` |
| lessThanNumber             | max (int)         | `{"validation": {"type": "lessThanNumber","max":100}}`           |
| lessThanEqualsToNumber     | max (int)         | `{"validation": {"type": "lessThanEqualsToNumber","max":100}}`   |
| greaterThanCurrency        | min (int, cents)  | `{"validation": {"type": "greaterThanCurrency","min":10000}}`    |
| greaterThanEqualsToCurrency| min (int, cents)  | `{"validation": {"type": "greaterThanEqualsToCurrency","min":0}}`|
| lessThanCurrency           | max (int, cents)  | `{"validation": {"type": "lessThanCurrency","max":10000000}}`    |
| lessThanEqualsToCurrency   | max (int, cents)  | `{"validation": {"type": "lessThanEqualsToCurrency","max":9999}}`|
| greaterThanLength          | min (int)         | `{"validation": {"type": "greaterThanLength","min":4}}`          |
| greaterThanEqualsToLength  | min (int)         | `{"validation": {"type": "greaterThanEqualsToLength","min":4}}`  |
| lessThanLength             | max (int)         | `{"validation": {"type": "lessThanLength","max":8}}`             |
| lessThanEqualsToLength     | max (int)         | `{"validation": {"type": "lessThanEqualsToLength","max":8}}`     |
| required                   | none              | `{"validation": {"type": "required"}}`                           |
| imei                       | none              | `{"validation": {"type": "imei"}}`                               |
| equals                     | value             | `{"validation": {"type": "equals", "value": true}}`              |

- For checkboxes, `equals` validator uses a boolean; for multiple-checkbox, uses an object.

---

## 5. Display Conditions

Control when a field/component is shown.

- **Format:**
```json
"displayConditions": [
  {
    "path": "spouse_included",
    "value": true,
    "condition": "===" // can also be !==, >=, <=
  }
]
```
- Logical combinations (AND/OR) are supported (nesting of "and"/"or").
- Can be placed on any input/display component.
- Used to make application (or nested list) fields contingent on prior quote schema responses.

---

## 6. List Components

- **Type:** `"type": "list"`
- **Fields:**
  - `"label"`: List label
  - `"outputPathList"`: The full path to the array in output (REQUIRED)
  - `"maxNumber"`: Maximum items (REQUIRED, default 20)
  - `"components"`: Array of component objects representing each item in the list (REQUIRED)
  - `"props"`: (addButtonLabel, removeButtonLabel, etc, optional)
- **Nested Pattern**: Lists can be nested by defining a `"list"` inside a list's components array.

*Example:*
```json
{
  "type": "list",
  "label": "Children",
  "outputPathList": "children",
  "maxNumber": 20,
  "props": {
    "addButtonLabel": "Add child"
  },
  "components": [
    {
      "type": "text",
      "key": "first_name",
      "label": "First Name *",
      "outputPath": "children",
      "validators": [
        {"validation": {"type": "required"}}
      ]
    }
  ]
}
```

---

## 7. Application Schema Specifics

- **Extending Data**: Application schemas add fields (e.g., names, dates) to *existing* objects collected in the quote schema.
- **Example**: If quote schema includes `"spouse_included"` and `"spouse.age"`, application schema adds `"spouse.first_name"`, `"spouse.last_name"`, etc.
- **displayConditions**: Always use to control relevance—fields must only show if relevant object exists.
- **Never Duplicate**: Don't add fields already collected in the quote schema.

---

## 8. Complete Examples

### **Quote Schema Example**
```json
[
  {
    "key": "age",
    "type": "number",
    "label": "Age *",
    "outputPath": "age",
    "validators": [
      {"validation": {"type": "required"}},
      {"validation": {"type": "greaterThanNumber", "min": 18}},
      {"validation": {"type": "lessThanNumber", "max": 70}}
    ]
  },
  {
    "type": "list",
    "label": "Children",
    "maxNumber": 20,
    "outputPathList": "children",
    "props": {"addButtonLabel": "Add child"},
    "components": [
      {
        "key": "age",
        "type": "number",
        "label": "Age",
        "outputPath": "children"
      }
    ]
  }
]
```

### **Application Schema Example**
```json
[
  {
    "type": "section-header",
    "key": "spouse_section",
    "label": "Spouse",
    "displayConditions": [
      {"path": "spouse_included", "value": true, "condition": "==="}
    ],
    "props": {"headingTag": "h5", "fontWeight": "bold"}
  },
  {
    "key": "first_name",
    "type": "text",
    "label": "First Name",
    "outputPath": "spouse.first_name",
    "displayConditions": [
      {"path": "spouse_included", "value": true, "condition": "==="}
    ],
    "validators": [{"validation": {"type": "required"}}]
  },
  {
    "type": "list",
    "label": "Children",
    "outputPathList": "children",
    "maxNumber": 20,
    "displayConditions": [
      {"path": "children_included", "value": true, "condition": "==="}
    ],
    "components": [
      {
        "key": "first_name",
        "type": "text",
        "label": "First Name *",
        "outputPath": "children",
        "validators": [{"validation": {"type": "required"}}]
      }
    ]
  }
]
```

---

## Use This Guide To:

- Identify all allowed component types and their required/optional fields.
- Structure validators exactly as shown using only approved types.
- Apply key/outputPath/currency/list rules rigorously.
- Use displayConditions to govern dynamic field presence.
- Compose both quote (baseline) and application (extending) schemas with proper data linkage and output mapping.