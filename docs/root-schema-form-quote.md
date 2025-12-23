# Root Schema Form Guide (Developer Assistant Summary)

---

## 1. Schema Overview

- The schema is an **array of objects** (each object = a form component).
- Components include fields (text, number, select, currency, etc.), layout elements (headers, lines), and groupings (list, object).
- Each component/object defines its type, label, properties, and logic (like validators or conditional display).
- Use strict rules for **naming, currency handling, outputPath, and validator types**.

---

## 2. Critical Rules

**Key Naming**
- No periods (.) in any key (use snake_case, e.g., `crew_member_name`).

**Currency Representation**
- All currency values are in cents (e.g., R100 or $100 is `10000`).

**outputPath**
- The last segment of `outputPath` must match the `key` unless duplicates exist.
- For list items, `outputPath` uses the parent list's path and a unique property (e.g., `crew_members.role`).

**Arrays and Lists**
- All list components require:
  - `outputPathList` (where the array is stored)
  - `maxNumber` (default `20` if not specified)
  - `components` (the schema for each list entry)

---

## 3. Available Component Types

Below are all accepted `type` values with their key properties and usage:

---

### **section-header**
- Layout/heading, not a data field.
- **Properties**:
  - `type`: "section-header"
  - `label`: section title
  - `props.headingTag`: (optional) HTML tag: "h1"-"h6"
  - `props.fontWeight`: (optional) e.g., "bold"
  - `props.indexNumber`: (optional) show step number
- **Example**:
  ```json
  {
    "type": "section-header",
    "label": "Policy Holder Details",
    "props": { "headingTag": "h4", "fontWeight": "bold" }
  }
  ```

---

### **text**
- Single line string input.
- **Properties**:
  - `key`, `type`: "text"
  - `label`
  - `outputPath`
  - `props.placeholder` (optional)
  - `validators`
- **Example**:
  ```json
  {
    "key": "first_name",
    "type": "text",
    "label": "First Name *",
    "outputPath": "first_name",
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **number**
- Integer or decimal input.
- **Properties**:
  - `key`, `type`: "number"
  - `label`, `outputPath`
  - `props.decimal` (optional: true for decimals)
  - `props.prefix` (optional)
  - `props.numberAsString` (optional: stores/display number as string)
  - `validators`
- **Example**:
  ```json
  {
    "key": "years_of_experience",
    "type": "number",
    "label": "Experience (years)",
    "outputPath": "years_of_experience",
    "props": { "decimal": false },
    "validators": [
      { "validation": { "type": "required" } },
      { "validation": { "type": "greaterThanNumber", "min": 0 } }
    ]
  }
  ```

---

### **currency**
- Monetary value (in cents).
- **Properties**:
  - `key`, `type`: "currency"
  - `label`, `outputPath`
  - `props.prefix` (e.g., "R", "$")
  - `validators`
- **Example**:
  ```json
  {
    "key": "monthly_premium",
    "type": "currency",
    "label": "Monthly Premium",
    "props": { "prefix": "R" },
    "outputPath": "monthly_premium",
    "validators": [
      { "validation": { "type": "required" } },
      { "validation": { "type": "greaterThanCurrency", "min": 1000 } }
    ]
  }
  ```

---

### **currency-slider**
- Currency input with slider control.
- All **currency** props plus:
  - `props.increment` (slider step, required)
- **Example**:
  ```json
  {
    "key": "insurance_amount",
    "type": "currency-slider",
    "label": "Insurance Amount",
    "outputPath": "insurance_amount",
    "props": { "prefix": "$", "increment": 10000 },
    "validators": [
      { "validation": { "type": "greaterThanCurrency", "min": 100000 } },
      { "validation": { "type": "lessThanCurrency", "max": 5000000 } }
    ]
  }
  ```

---

### **number-slider**
- Number input with slider.
- All **number** props plus:
  - `props.increment` (slider step)
- **Example**:
  ```json
  {
    "key": "age_slider",
    "type": "number-slider",
    "label": "Select Age",
    "outputPath": "age",
    "props": { "increment": 1 },
    "validators": [
      { "validation": { "type": "greaterThanNumber", "min": 17 } },
      { "validation": { "type": "lessThanNumber", "max": 100 } }
    ]
  }
  ```

---

### **select**
- Dropdown selection.
- **Properties**:
  - `key`, `type`: "select"
  - `label`, `outputPath`
  - `options`: array of `{ label, value }`
  - `validators`
  - `datastore` (optional: remote source for options)
- **Example**:
  ```json
  {
    "key": "vehicle_type",
    "type": "select",
    "label": "Vehicle Type",
    "outputPath": "vehicle_type",
    "options": [
      { "label": "Car", "value": "car" },
      { "label": "Motorcycle", "value": "motorcycle" }
    ],
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **multiple-checkbox**
- Multiple selection, rendered as checkboxes.
- **Properties**:
  - `key`, `type`: "multiple-checkbox"
  - `label`, `outputPath`
  - `options`: array of `{ label, value }`
  - `validators`
- **Example**:
  ```json
  {
    "key": "health_conditions",
    "type": "multiple-checkbox",
    "label": "Select existing conditions",
    "outputPath": "health_conditions",
    "options": [
      { "label": "Asthma", "value": "asthma" },
      { "label": "Diabetes", "value": "diabetes" }
    ],
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **checkbox**
- Single boolean checkbox (on/off).
- **Properties**:
  - `key`, `type`: "checkbox"
  - `label`, `outputPath`
  - `defaultValue` (optional)
  - `validators`
- **Example**:
  ```json
  {
    "key": "agree_terms",
    "type": "checkbox",
    "label": "Agree to Terms",
    "outputPath": "agree_terms",
    "defaultValue": false,
    "validators": [
      { "validation": { "type": "required" } },
      { "validation": { "type": "equals", "value": true } }
    ]
  }
  ```

---

### **checkbox-button**
- A toggle presented as two side-by-side buttons.
- **Properties**:
  - `key`, `type`: "checkbox-button"
  - `label`, `outputPath`
  - `options`: array of 2 `{label, value}` (true/false)
  - `validators`
- **Example**:
  ```json
  {
    "key": "has_dependents",
    "type": "checkbox-button",
    "label": "Has Dependents?",
    "outputPath": "has_dependents",
    "options": [
      { "label": "Yes", "value": true },
      { "label": "No", "value": false }
    ],
    "validators": [
      { "validation": { "type": "required" } }
    ]
  }
  ```

---

### **radio/radio-button**
- Single selection from a small set.
- **Properties**:
  - `key`, `type`: "radio" or "radio-button"
  - `label`, `outputPath`
  - `options`: array of `{label, value}`
  - `validators`
- **Example**:
  ```json
  {
    "key": "gender",
    "type": "radio",
    "label": "Gender",
    "outputPath": "gender",
    "options": [
      { "label": "Male", "value": "male" },
      { "label": "Female", "value": "female" }
    ],
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **list**
- Repeatable sub-form. Contains an array of sub-components.
- **Properties**:
  - `type`: "list"
  - `label`
  - `props.addButtonLabel` (optional)
  - `components`: array of sub-components (any valid type)
  - `outputPathList`: string (required; the property name for the array)
  - `maxNumber`: max items (required; default 20)
  - `minNumber` (optional)
- **Required**: Each list sub-component must set its `outputPath` using the parent list's path for namespacing.
- **Example**:
  ```json
  {
    "type": "list",
    "label": "Beneficiaries",
    "props": { "addButtonLabel": "Add Beneficiary" },
    "maxNumber": 5,
    "components": [
      {
        "type": "text",
        "key": "beneficiary_name",
        "label": "Name",
        "outputPath": "beneficiaries.beneficiary_name",
        "validators": [
          { "validation": { "type": "required" } }
        ]
      }
    ],
    "outputPathList": "beneficiaries"
  }
  ```

---

### **object**
- Groups multiple fields but does not repeat.
- **Properties**:
  - `type`: "object"
  - `label` (optional)
  - `key` (required)
  - `components`: array of subfields
- **Example**:
  ```json
  {
    "type": "object",
    "key": "address",
    "label": "Address Details",
    "components": [
      {
        "type": "text",
        "key": "street",
        "label": "Street",
        "outputPath": "address.street",
        "validators": [
          { "validation": { "type": "required" } }
        ]
      }
    ]
  }
  ```

---

### **paragraph**
- Displays static explanatory text.
- **Properties**:
  - `type`: "paragraph"
  - `label`: the text content
- **Example**:
  ```json
  {
    "type": "paragraph",
    "label": "You must provide your valid ID number to continue."
  }
  ```

---

### **horizontal-line**
- Renders a horizontal rule/etc.
- **Properties**:
  - `type`: "horizontal-line"
  - `label` (optional)
- **Example**:
  ```json
  { "type": "horizontal-line" }
  ```

---

### **blank-space**
- Adds vertical space.
- **Properties**:
  - `type`: "blank-space"
  - `label` (optional)
- **Example**:
  ```json
  { "type": "blank-space" }
  ```

---

### **cellphone**
- Specific text field for phone numbers.
- **Properties**:
  - `key`, `type`: "cellphone"
  - `label`, `outputPath`
  - `validators`
- **Example**:
  ```json
  {
    "key": "contact_number",
    "type": "cellphone",
    "label": "Cellphone *",
    "outputPath": "contact_number",
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **date-picker**
- Date selection input.
- **Properties**:
  - `key`, `type`: "date-picker"
  - `label`, `outputPath`
  - `validators`
- **Example**:
  ```json
  {
    "key": "dob",
    "type": "date-picker",
    "label": "Date of Birth",
    "outputPath": "dob",
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

### **country**
- Dropdown for countries.
- **Properties**:
  - `key`, `type`: "country"
  - `label`, `outputPath`
  - `validators`
- **Example**:
  ```json
  {
    "key": "country_of_residence",
    "type": "country",
    "label": "Country of Residence",
    "outputPath": "country_of_residence",
    "validators": [{ "validation": { "type": "required" } }]
  }
  ```

---

## 4. Validators Reference

**Apply only the validator types listed below. Each `validators` array accepts objects:**
```json
{ "validation": { <validator properties> } }
```
**Validator Types & Their Structure:**

| Validator Type                        | Accepted On (type)                | Structure Example                                                              |
|---------------------------------------|-----------------------------------|-------------------------------------------------------------------------------|
| required                              | All                               | `{ "validation": { "type": "required" } }`                                    |
| za_id                                 | text, etc.                        | `{ "validation": { "type": "za_id" } }`                                       |
| email                                 | text                              | `{ "validation": { "type": "email" } }`                                       |
| imei                                  | number, text                      | `{ "validation": { "type": "imei" } }`                                        |
| greaterThanNumber                     | number, number-slider             | `{ "validation": { "type": "greaterThanNumber", "min": 5 } }`                 |
| greaterThanEqualsToNumber             | number, number-slider             | `{ "validation": { "type": "greaterThanEqualsToNumber", "min": 10 } }`        |
| lessThanNumber                        | number, number-slider             | `{ "validation": { "type": "lessThanNumber", "max": 99 } }`                   |
| lessThanEqualsToNumber                | number, number-slider             | `{ "validation": { "type": "lessThanEqualsToNumber", "max": 100 } }`          |
| greaterThanCurrency                   | currency*, currency-slider        | `{ "validation": { "type": "greaterThanCurrency", "min": 10000 } }`           |
| greaterThanEqualsToCurrency           | currency*, currency-slider        | `{ "validation": { "type": "greaterThanEqualsToCurrency", "min": 5000 } }`    |
| lessThanCurrency                      | currency*, currency-slider        | `{ "validation": { "type": "lessThanCurrency", "max": 99999 } }`              |
| lessThanEqualsToCurrency              | currency*, currency-slider        | `{ "validation": { "type": "lessThanEqualsToCurrency", "max": 500000 } }`     |
| greaterThanLength                     | text, select, etc.                | `{ "validation": { "type": "greaterThanLength", "min": 3 } }`                 |
| greaterThanEqualsToLength             | text, select, etc.                | `{ "validation": { "type": "greaterThanEqualsToLength", "min": 4 } }`         |
| lessThanLength                        | text, select, etc.                | `{ "validation": { "type": "lessThanLength", "max": 12 } }`                   |
| lessThanEqualsToLength                | text, select, etc.                | `{ "validation": { "type": "lessThanEqualsToLength", "max": 8 } }`            |
| equals                                | checkbox, checkbox-button,        | `{ "validation": { "type": "equals", "value": true } }` (or value object)     |
|                                       | multiple-checkbox, etc.           |                                                                               |

> *Currency values must be in cents.

**For checkbox/multiple-checkbox/checkbox-button**:  
- Use `equals` with `value` (boolean or object) as needed.

---

## 5. Display Conditions

Show/hide fields based on another field's value.

**Schema:**
```json
"displayConditions": [
  {
    "path": "dependents.has_children",
    "condition": "===",
    "value": true
  }
]
```
- `path`: Field to check (string, uses output path of target field).
- `condition`: One of: `"==="`, `"!=="`, `">="`, `"<="`
- `value`: Type matches the condition:
  - Number for `">="`/`"<="`
  - String/number/boolean/null for strict equals/not-equals
- You can nest with `and`/`or` arrays for complex rules.

**Example with nesting:**
```json
"displayConditions": [
  {
    "path": "age",
    "condition": ">=",
    "value": 18,
    "and": [
      { "path": "employed", "condition": "===", "value": true }
    ]
  }
]
```

---

## 6. List Components

Lists enable repeatable groups of fields (arrays).

- `type`: "list"
- `outputPathList`: where the list array is stored (required)
- `maxNumber`: max records in the list (required, default 20)
- `minNumber`: minimum items (optional)
- `components`: array of subcomponents (any type incl. nested "list")
- **Nested lists** are allowed following the same pattern.

**Example:**
```json
{
  "type": "list",
  "label": "Drivers",
  "maxNumber": 3,
  "components": [
    {
      "type": "text",
      "key": "driver_name",
      "label": "Driver Name",
      "outputPath": "drivers.driver_name",
      "validators": [{ "validation": { "type": "required" } }]
    }
  ],
  "outputPathList": "drivers"
}
```
- Each component in a list must set `outputPath` with the list path prefix.

**Nested List Example:**
```json
{
  "type": "list",
  "label": "Company Cars",
  "outputPathList": "company_cars",
  "maxNumber": 5,
  "components": [
    {
      "type": "list",
      "label": "Drivers",
      "outputPathList": "company_cars.drivers",
      "maxNumber": 3,
      "components": [
        {
          "type": "text",
          "key": "driver_name",
          "label": "Driver Name",
          "outputPath": "company_cars.drivers.driver_name",
          "validators": [{ "validation": { "type": "required" } }]
        }
      ]
    }
  ]
}
```

---

## 7. Application Schema Specifics

- Application schemas follow all the same rules.
- All outputs are arrays of objects; use lists for repeated records and objects or fields for singletons.

---

## 8. Complete Example

### **Comprehensive JSON Schema**

```json
[
  {
    "type": "section-header",
    "label": "Policy Details",
    "props": { "headingTag": "h3", "fontWeight": "bold" }
  },
  {
    "key": "policy_number",
    "type": "text",
    "label": "Policy Number",
    "outputPath": "policy_number",
    "validators": [
      { "validation": { "type": "required" } },
      { "validation": { "type": "greaterThanLength", "min": 5 } }
    ]
  },
  {
    "key": "start_date",
    "type": "date-picker",
    "label": "Start Date",
    "outputPath": "start_date",
    "validators": [ { "validation": { "type": "required" } } ]
  },
  {
    "type": "list",
    "label": "Insured Items",
    "props": { "addButtonLabel": "Add Item" },
    "outputPathList": "items",
    "maxNumber": 8,
    "components": [
      {
        "type": "section-header",
        "label": "Item",
        "props": { "headingTag": "h4" }
      },
      {
        "key": "item_description",
        "type": "text",
        "label": "Description",
        "outputPath": "items.item_description",
        "validators": [ { "validation": { "type": "required" } } ]
      },
      {
        "key": "item_value",
        "type": "currency",
        "label": "Insured Value",
        "props": { "prefix": "$" },
        "outputPath": "items.item_value",
        "validators": [
          { "validation": { "type": "required" } },
          { "validation": { "type": "greaterThanCurrency", "min": 1000 } }
        ]
      }
    ]
  },
  {
    "key": "accept_terms",
    "type": "checkbox",
    "label": "I accept the terms and conditions",
    "outputPath": "accept_terms",
    "validators": [
      { "validation": { "type": "required" } },
      { "validation": { "type": "equals", "value": true } }
    ]
  }
]
```
---

**Use only these shapes, property names, component types, and validator types when authoring Root schemas.**