# Root Claim Blocks Guide

This guide summarizes the Root Insurance Platform's claim workflow block schema system for AI assistants and developers. It presents all block types, their properties, state serialization, and practical JSON patterns.

---

## 1. Claim Blocks Overview

**Claim blocks** are modular units forming a claim workflow UI for data collection, selection, information display, and actionable requests (like payout). Each block type has:
- *Properties*: For UI and validation.
- *State*: Captures user data or backend status.
- *Conditions*: Used to show/hide or change behavior based on claim data.

Blocks are usually defined in schemas and instantiated as state objects.

---

## 2. Block Types Reference

### Input Blocks

#### **input.text**
- **type**: `"input.text"`
- **Properties**: `key` (string, required), `title` (required), `description` (optional), `placeholder` (optional), `defaultValue` (optional), `min_length`/`max_length` (optional).
- **State**: 
  ```json
  { "type": "input.text", "value": "example string" }
  ```

#### **input.number**
- **type**: `"input.number"`
- **Properties**: `key`, `title` (required), `description` (optional), `placeholder` (number), `defaultValue`, `min`/`max` (numbers, optional).
- **State**:
  ```json
  { "type": "input.number", "value": 36 }
  ```

#### **input.currency**
- **type**: `"input.currency"`
- **Properties**: `key`, `title`, `isoCode` (optional, currency code), `placeholder` (number, optional), `min`/`max` (optional).
- **State**:
  ```json
  { "type": "input.currency", "value": 12300 }
  ```
  *value is integer cents*

#### **input.date**
- **type**: `"input.date"`
- **Properties**: `key`, `title`, `description` (optional), `default_value` (YYYY-MM-DD), `placeholder`, `min`/`max` (date string).
- **State**:
  ```json
  { "type": "input.date", "value": "2024-04-10" }
  ```

#### **input.time**
- **type**: `"input.time"`
- **Properties**: `key`, `title`, `description` (optional), `placeholder`, `default_value` (HH:mm format).
- **State**:
  ```json
  { "type": "input.time", "value": "13:30" }
  ```

#### **input.paragraph**
- **type**: `"input.paragraph"`
- **Properties**: `key`, `title`, `description` (optional), `placeholder` (optional), `min_length`/`max_length` (optional).
- **State**:
  ```json
  { "type": "input.paragraph", "value": "Detailed answer here..." }
  ```

---

### Selection Blocks

#### **dropdown**
- **type**: `"dropdown"`
- **Properties**: `key`, `title`, `description` (optional), `default_value` (optional), 
  - `options` (array of `{ key, value }`), or
  - `datastore` (dynamic options).
- **State**:
  ```json
  { "type": "dropdown", "option_key": "us", "option_value": "United States" }
  ```

#### **radio**
- **type**: `"radio"`
- **Properties**: `key`, `title`, `description` (optional), `default_value` (optional), `options` (array of `{ key, value }`, required).
- **State**:
  ```json
  { "type": "radio", "option_key": "yes", "option_value": "Yes" }
  ```

#### **checkbox**
- **type**: `"checkbox"`
- **Properties**: `key`, `title`, `default_value` (boolean, required).
- **State**:
  ```json
  { "type": "checkbox", "value": true }
  ```

---

### Display Blocks

#### **heading**
- **type**: `"heading"`
- **Properties**: `key`, `title`.
- **State**:
  ```json
  { "type": "heading" }
  ```

#### **markdown**
- **type**: `"markdown"`
- **Properties**: `key`, `markdown` (string).
- **State**:
  ```json
  { "type": "markdown" }
  ```

#### **alert**
- **type**: `"alert"`
- **Properties**: `key`, `markdown` (message), `color` (enum: 'primary', 'secondary', etc.).
- **State**:
  ```json
  { "type": "alert" }
  ```

#### **divider**
- **type**: `"divider"`
- **Properties**: `key` (string).
- **State**:
  ```json
  { "type": "divider" }
  ```

---

### Action Blocks

#### **payout_request**
- **type**: `"payout_request"`
- **Properties**:  
  - `key`
  - `title`
  - `description` (optional)
  - `amount` (required)
  - `payee` (object with `type`, `amount`, `policyholder_id`, or if type 'beneficiary', detailed details below)
    - For `type: "beneficiary"`:
      - `first_name`, `last_name` (required)
      - `date_of_birth` (optional)
      - `identification`: `{ type: "id"|"passport", number, country }`
      - `percentage` (string/number, required)
      - `cellphone` (optional)
      - `email` (optional)
      - `payment_details` (object: `{ type: "eft", details: { bank_name, branch_code, account_type, account_number } }`, optional)
- **State**:
  ```json
  {
    "type": "payout_request",
    "payout_request_id": "UUID-string",
    "status": "pending"
  }
  ```

#### **fulfillment_request**
- **type**: `"fulfillment_request"`
- **Properties**:
  - `key`, `title`, `description` (optional)
  - `fulfillment_type_key` (required)
  - `fulfillment_data` (object, required)
- **State**:
  ```json
  {
    "type": "fulfillment_request",
    "fulfillment_request_id": "UUID-string",
    "status": "created"
  }
  ```

#### **annuity_request**
- **type**: `"annuity_request"`
- **Properties**:
  - `key`, `description` (required)
  - `frequency`: `{ type: (enum), time_of_day, day_of_month, month_of_year }`
  - `duration`: `{ count (optional), end_date (optional) }`
  - `amount` (required)
- **State**:
  ```json
  {
    "type": "annuity_request",
    "annuity_request_id": "UUID-string"
  }
  ```

#### **group**
- **type**: `"group"`
- **Properties**:
  - `key`
  - `title`
  - `collapsible` (boolean)
  - `blocks`: array of nested blocks (must omit action blocks and groups—no recursion; see Group Blocks section).
- **State**:
  ```json
  { "type": "group" }
  ```

---

## 3. Block Properties (Common)

All blocks can be wrapped with conditional hiding/showing/enabling:
- `show_if` (string/expression/boolean, optional)
- `hide_if` (string/expression/boolean, optional)
- `disabled_if` (string/expression/boolean, optional)
- `required_if` (string/expression/boolean, optional)

*Example nested block wrapper:*
```json
{
  "show_if": "{{claim.country == 'ZA'}}",
  "block": {
    "type": "input.text",
    "key": "license",
    "title": "License Number"
  }
}
```

---

## 4. Display Conditions

Blocks can be configured with display/validation conditions:
- `show_if`: Show only if expression evaluates true.
- `hide_if`: Hide if expression evaluates true.
- `disabled_if`: Disable if expression evaluates true.
- `required_if`: Mark as required if expression evaluates true.

Expressions can reference claim data fields.

---

## 5. Payout/Fulfillment Blocks (Detailed Structure & State)

### **payout_request block structure**
```json
{
  "type": "payout_request",
  "key": "pay1",
  "title": "Pay Beneficiary",
  "amount": 150000,
  "payee": {
    "type": "beneficiary",
    "amount": "150000",
    "first_name": "Alice",
    "last_name": "Smith",
    "percentage": "100",
    "identification": {
      "type": "id",
      "number": "9001015800089",
      "country": "ZA"
    },
    "cellphone": {
      "country": "ZA",
      "number": "0821234567"
    },
    "email": "alice@example.com",
    "payment_details": {
      "type": "eft",
      "details": {
        "bank_name": "BankName",
        "branch_code": "12345",
        "account_type": "cheque",
        "account_number": "1234567890"
      }
    }
  }
}
```
- **State:**  
  ```json
  {
    "type": "payout_request",
    "payout_request_id": "uuid-value",
    "status": "pending"
  }
  ```

### **fulfillment_request block structure**
```json
{
  "type": "fulfillment_request",
  "key": "ff1",
  "title": "Courier Laptop",
  "fulfillment_type_key": "courier",
  "fulfillment_data": {
    "address": "123 Main Rd, City"
  }
}
```
- **State:**  
  ```json
  {
    "type": "fulfillment_request",
    "fulfillment_request_id": "uuid-value",
    "status": "created"
  }
  ```

---

## 6. Group Blocks (Nested Patterns)

A **group** block is a container for other blocks (except group, payout_request, fulfillment_request, annuity_request).
- **Properties:** `type`, `key`, `title`, `collapsible`, `blocks` (array).
- Each block in `blocks` is wrapped like:
  ```json
  {
    "show_if": "{{expression}}",
    "block": { /* block object here */ }
  }
  ```
  (All four conditional keys are optional.)

- Example:
  ```json
  {
    "type": "group",
    "key": "claimantSection",
    "title": "Claimant Details",
    "collapsible": true,
    "blocks": [
      {
        "block": {
          "type": "input.text",
          "key": "claimantName",
          "title": "Claimant Name"
        }
      },
      {
        "show_if": "{{claim.hasLicense}}",
        "block": {
          "type": "input.text",
          "key": "claimantLicense",
          "title": "License Number"
        }
      }
    ]
  }
  ```

---

## 7. Block State Reference

For **every block type**, the state has the following general pattern:

- **Input & Selection Blocks:**  
  `{ type, value }` _or_ `{ type, option_key, option_value }`
- **Display Blocks:**  
  `{ type }`
- **Checkbox:**  
  `{ type, value: true|false }`
- **Dropdown/Radio:**  
  `{ type, option_key, option_value }`
- **Action Blocks:**  
  - `payout_request`: `{ type, payout_request_id, status }`
  - `fulfillment_request`: `{ type, fulfillment_request_id, status }`
  - `annuity_request`: `{ type, annuity_request_id }`
- **Groups:**  
  `{ type }`

---

## 8. Complete Examples

### Typical claim block form with conditions

```json
[
  {
    "block": {
      "type": "heading",
      "key": "section_intro",
      "title": "Incident Details"
    }
  },
  {
    "block": {
      "type": "input.text",
      "key": "place",
      "title": "Incident Location",
      "description": "Full address"
    }
  },
  {
    "show_if": "{{claim.incident_type == 'fire'}}",
    "block": {
      "type": "input.paragraph",
      "key": "fire_details",
      "title": "Describe the fire",
      "min_length": 20
    }
  },
  {
    "block": {
      "type": "group",
      "key": "insuredInfo",
      "title": "Insured Information",
      "collapsible": true,
      "blocks": [
        {
          "block": {
            "type": "input.text",
            "key": "insuredName",
            "title": "Insured Name"
          }
        },
        {
          "block": {
            "type": "dropdown",
            "key": "insuredCountry",
            "title": "Country",
            "options": [
              { "key": "za", "value": "South Africa" },
              { "key": "us", "value": "United States" }
            ]
          }
        }
      ]
    }
  }
]
```

---

## Enums & Color Values

- **BlockColor**: `'muted' | 'primary' | 'success' | 'info' | 'warning' | 'danger' | 'white'`
- **AlertColor**: `'primary' | 'secondary' | 'success' | 'danger' | 'warning' | 'info' | 'light' | 'dark'`

---

## Notes

- Only one level of `group` nesting is allowed.
- Only blocks listed under nestable block schemas may be included in `group.blocks`.
- ALL block types and block state shape details are preserved above.
- For per-block validation, check required/optional property notes per type above.

---

**End of summary.**