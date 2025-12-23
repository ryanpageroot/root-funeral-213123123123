# AI Agent Instructions for Root Funeral

## CRITICAL: Read This Entire File Before Making Changes

This file contains ALL the context you need to work with this product module. Do NOT skip any section.

## Project Structure

- `code/` - Product module JavaScript code files (NO import/export statements - all functions are global)
- `code/unit-tests/` - Unit tests for the product module
- `workflows/` - JSON schemas for quote, application, alteration hooks, and claims
- `workflows/alteration-hooks/` - Alteration hook schemas (one JSON file per hook)
- `documents/` - HTML templates for policy documents
- `.root-config.json` - Product module configuration (MUST be updated when adding hooks/functions)

## Key Rules

1. **No import/export statements** - All functions are available globally
2. **Always update .root-config.json** - When adding alteration hooks, scheduled functions, or fulfillment types
3. **Validate all inputs** - Use Joi validation schemas
4. **Follow existing patterns** - Check the code examples below

---

# CONFIGURATION GUIDE (.root-config.json)

**CRITICAL**: When you add a new alteration hook, scheduled function, or fulfillment type, you MUST update `.root-config.json`.

### 1. CRITICAL: Updating .root-config.json

When making changes to a product module, you MUST update the .root-config.json file accordingly:

#### Adding Alteration Hooks

When you create a new alteration hook, you MUST:
1. Create the schema file: `workflows/alteration-hooks/{hook_key}.json`
2. Add the hook functions in `code/main.js`:  
   - `validate{HookName}AlterationHookRequest()`
   - `get{HookName}Alteration()`
   - `apply{HookName}Alteration()`
3. **MUST** register in `.root-config.json`:

```json
{
  "alterationHooks": [
    { "key": "existing_hook", "name": "Existing Hook" },
    { "key": "your_new_hook", "name": "Your New Hook" }
  ]
}
```

#### Adding Scheduled Functions

When you create a new scheduled function, you MUST:
1. Add the function in `code/main.js`
2. **MUST** register in `.root-config.json`:

```json
{
  "scheduledFunctions": [
    {
      "functionName": "applyAnnualIncrease",
      "policyStatuses": ["active", "lapsed"],
      "frequency": {
        "type": "yearly",
        "timeOfDay": "04:00",
        "dayOfMonth": 1,
        "monthOfYear": "january"
      }
    }
  ]
}
```

#### Adding Fulfillment Types

When you add a new fulfillment type, you MUST register in `.root-config.json`:

```json
{
  "fulfillmentTypes": [
    {
      "key": "bank_transfer",
      "label": "Bank Transfer",
      "fulfillmentData": {
        "account_number": { "label": "Account Number", "valueType": "string" },
        "bank_name": { "label": "Bank Name", "valueType": "string" }
      }
    }
  ]
}
```

---

### 2. .root-config.json Top-Level Structure

```json
{
  "$schema": "https://api.rootplatform.com/v1/cli/json-schemas/root-config",
  "productModuleName": "My Product",
  "productModuleKey": "my_product",
  "organizationId": "uuid",
  "host": "https://api.rootplatform.com",
  "stack": "node",
  "codeFileOrder": ["main.js"],
  "settings": { /* See below for structure */ },
  "alterationHooks": [ /* Array of { key, name } */ ],
  "scheduledFunctions": [ /* Array of scheduled function configs */ ],
  "fulfillmentTypes": [ /* Array of fulfillment type configs */ ]
}
```

---

### 3. Settings Reference

#### General Settings

- **policySchemeType**  
  Type: string  
  Purpose: Product scheme type  
  Valid values: `"individual"`, `"group"`

- **dashboardIssuingEnabled**  
  Type: boolean  
  Purpose: Allow policies to be issued from dashboard

- **overridePolicyModuleDataDisplay**  
  Type: boolean  
  Purpose: Control dashboard display via custom code function

- **activatePoliciesOnEvent**  
  Type: string  
  Purpose: When policy becomes active  
  Valid values: `"policy_issued"`, `"payment_method_assigned"`, `"first_successful_payment"`, `"none"`

- **canReactivatePolicies**  
  Type: boolean  
  Purpose: Allow reactivation of lapsed/cancelled policies

- **notTakenUpEnabled**  
  Type: boolean  
  Purpose: Enable NTU (Not Taken Up) on first payment failure

- **notTakenUp**  
  Type: object  
  Purpose: Configure failed payments threshold for NTU  
  Properties:
    - enabled: boolean
    - failedPaymentsBeforeNTU: integer (≥1)

- **preventPolicyLapseAndNTU**  
  Type: boolean  
  Purpose: Allow setting a period to prevent policy lapse/NTU state

- **canRequote**  
  Type: boolean (deprecated)  
  Purpose: Enable requote hook (deprecated; replaced by alteration hooks)

- **welcomeLetterEnabled**  
  Type: boolean  
  Purpose: Enable sending welcome letter

- **policyAnniversaryNotification**  
  Type: object or null  
  Purpose: Send anniversary notification
  - daysBeforeToSend: integer (days in advance to send)

- **policyDocuments**  
  Type: array  
  Purpose: Configuration for policy documents  
  Item properties:
    - type: string (`"policy_schedule"`, `"terms"`, `"welcome_letter"`, `"policy_anniversary"`, `"certificate"`, `"supplementary_terms"`)
    - fileName: string (optional, handlebars supported)
    - enabled: boolean (only for `"certificate"`)
    - supplementaryTermsType: string (only for `"supplementary_terms"`, filename of supplementary PDF sans extension)

- **policyNumberSchema**  
  Type: object or null  
  Purpose: Customize policy number format  
  Properties:
    - characterSet: string
    - length: integer (min 1)
    - prefix: string (optional)
    - suffix: string (optional)

- **defaultStatus**  
  Type: string  
  Purpose: Initial status for new policies  
  Valid values: `"pending"`, `"pending_initial_payment"`

#### Policyholder Settings

- **policyholder**  
  Type: object  
  Purpose: Allowed policyholder types and fields  
  Properties:
    - individualsAllowed: boolean (must have at least one of individualsIdAllowed or individualsPassportAllowed true)
    - individualsIdAllowed: boolean
    - individualsPassportAllowed: boolean
    - individualsCellphoneAllowed: boolean
    - individualsEmailAllowed: boolean
    - individualsCustomIdAllowed: boolean
    - customIdName: string
    - idCountry: string (ISO Alpha-2 country code)
    - companiesAllowed: boolean
    - individualPolicyholderFields: object  
      - address.suburb.required: boolean
      - dateOfBirth.required: boolean
      - gender.hidden: boolean
      - email.required: boolean (if configured)

#### Beneficiaries

- **beneficiaries**  
  Type: object or null  
  Purpose: Control use/requirements for policy beneficiaries  
  Properties:
    - makePolicyholderABeneficiary: boolean
    - min: integer
    - max: integer
    - individualBeneficiaryFields: object  
      - address.displayAddress: boolean
      - dateOfBirth.required: boolean

#### Policy Status and Lifecycle

- **gracePeriod**  
  Type: object  
  Purpose: Lapse rules and options  
  Properties:
    - lapseOn: object (any subset of rules below; set rule to null to disable):
        - afterFirstMissedPayment: { period: integer, periodType: "days"|"months"|"years" }
        - consecutiveMissedPayments: { number: integer }
        - missedPaymentsOverPolicyTerm: { number: integer }
        - missedPaymentsWithinPeriod: { number: integer, period: integer, periodType: "days"|"months"|"years" }
    - lapseExclusionRules:
        - lapsePolicyWithProcessingPayment: boolean (default: false)
        - arrearsThreshold: object { enabled: boolean, thresholdInCents: string (number or 'policy_premium') }
        - excludeArrearsFromLapseCalculation: boolean (default: false)

- **waitingPeriod**  
  Type: object  
  Purpose: Warn on claims lodged within the waiting period  
  Properties:  
    - applyTo: { theFullPolicy: { period: integer, periodType: string ("days","months","years") } or null }

- **coolingOffPeriod**  
  Type: object  
  Purpose: Refund if policy cancelled in this period  
  Properties:  
    - applyTo: { theFullPolicy: { period: integer, periodType: string ("days","months","years"), refundType: "all_premiums" } or null }

#### Billing Settings

All settings appear under `billing` in `settings`.

##### Example Structure

```json
"billing": {
  "allowStartDateChange": true,
  "billingFrequency": "monthly",
  "consecutiveFailedPaymentsAllowed": 5,
  "currency": "ZAR",
  "enableBillingOnSandbox": true,
  "paymentSubmissionLeadTime": 0,
  "proRataBilling": {
    "enabled": false,
    "proRataBillingOnIssue": false,
    "minimumAmount": 0
  },
  "retryFailedPayments": {
    "enabled": true,
    "daysBetweenRetries": 5,
    "numberOfRetries": 2
  },
  "disableDebitPremiums": false,
  "billBeforeWeekendEnabled": false,
  "minimumPaymentAmount": {
    "enabled": true,
    "amountInCents": 1000
  },
  "combineProRataAndPremium": {
    "enabled": true,
    "daysBeforeBilling": 5
  },
  "doNotBlockPaymentMethodFailureCodes": {
    "enabled": false,
    "codes": []
  },
  "disableBillingDayAdjustments": {
    "enabled": false
  },
  "clientStatementReference": "DINOSURE",
  "paymentMethodTypes": {
    "debitOrders": {
      "enabled": true,
      "naedoPoliciesInArrears": true,
      "strategy": "best_effort"
    },
    "card": {
      "enabled": false
    },
    "eft": {
      "enabled": false
    },
    "external": {
      "enabled": false,
      "createPayments": false,
      "disablePaymentCreationForKeys": []
    }
  }
}
```

##### Property Details

- **allowStartDateChange**  
  Type: boolean  
  User may change policy start date after start. Enables adjustments.

- **billingFrequency**  
  Type: string  
  Billing interval  
  Valid values: `"monthly"`, `"yearly"`, `"once_off"`, `"weekly"`, `"daily"`

- **consecutiveFailedPaymentsAllowed**  
  Type: integer  
  Consecutive failures before payment method is blocked; default is 4

- **currency**  
  Type: string  
  Billing currency (ISO 4217)

- **enableBillingOnSandbox**  
  Type: boolean  
  Enable billing in sandbox/testing environments

- **paymentSubmissionLeadTime**  
  Type: integer  
  Days before due date to submit payment

- **proRataBilling**  
  Type: object  
  Bill for portion of first period  
  - enabled: boolean
  - proRataBillingOnIssue: boolean
  - minimumAmount: integer (deprecated, set 0)

- **retryFailedPayments**  
  Type: object  
  - enabled: boolean
  - daysBetweenRetries: number
  - numberOfRetries: number

- **disableDebitPremiums**  
  Type: boolean  
  Disable all debits for premiums on policy

- **minimumPaymentAmount**  
  Type: object  
  - enabled: boolean
  - amountInCents: number (minimum payment threshold; use lower of this and policy premium)

- **combineProRataAndPremium**  
  Type: object  
  - enabled: boolean
  - daysBeforeBilling: number (combine if pro-rata and premium due within this many days)

- **doNotBlockPaymentMethodFailureCodes**  
  Type: object  
  - enabled: boolean
  - codes: array of string (do not block methods if payments fail for these codes)

- **disableBillingDayAdjustments**  
  Type: object  
  - enabled: boolean (disable auto pro-rata ledger adjustments on billing day changes)

- **clientStatementReference**  
  Type: string  
  Up to 10 chars, displays on policyholder's statement

- **billBeforeWeekendEnabled**  
  Type: boolean  
  Bill before non-processing days (Sundays/holidays) if enabled (default: after)

- **paymentMethodTypes**  
  Type: object  
  Allowed payment method configurations:

  - **debitOrders**  
    - enabled: boolean  
    - naedoPoliciesInArrears: boolean (require DebiCheck for arrears, only with 'best_effort')
    - strategy: string (see below)  
      Valid: `"same_day"`, `"naedo"`, `"debicheck"`, `"best_effort"`, `"two_day"` (deprecated)
    - assumeSuccess: object (optional)  
      - enabled: boolean
      - daysAfterPaymentDate: integer
    - disablePaymentCreationForKeys: array (optional)

  - **card**  
    - enabled: boolean

  - **eft**  
    - enabled: boolean

  - **external**  
    - enabled: boolean
    - createPayments: boolean  
    - disablePaymentCreationForKeys: array (optional)

#### Claims (If relevant)

- **claims**  
  Type: object  
  Purpose: Claims workflow labels and assignment  
  Properties:
    - documentLabels: array of string
    - checklistItems: array of string
    - claimAssignmentMethod: string (`"round_robin"`, `"manual"`, `"product_module"`)
    - enableClaimAssignments: boolean

---

### 4. Alteration Hooks Configuration

- To register an alteration hook:
  - Add `{ "key": "hook_key", "name": "Descriptive Name" }` to the `alterationHooks` array.
  - Each hook must be implemented in code as:
    - `validate{HookName}AlterationHookRequest()`
    - `get{HookName}Alteration()`
    - `apply{HookName}Alteration()`
  - Provide a corresponding schema in `workflows/alteration-hooks/{hook_key}.json`.

**Example:**
```json
{
  "alterationHooks": [
    { "key": "address_change", "name": "Change Address" }
  ]
}
```

---

### 5. Scheduled Functions Configuration

- To register a scheduled function, add an entry to the `scheduledFunctions` array.

**Properties:**
- functionName: string (required)
- policyStatuses: array of strings (`"active"`, `"lapsed"`, `"pending"`, `"pending_initial_payment"`, etc.)  
- frequency: object  
  Required structure depends on frequency type:

  - **Daily**  
    ```json
    {
      "type": "daily",
      "timeOfDay": "04:00"
    }
    ```
  - **Weekly**
    ```json
    {
      "type": "weekly",
      "dayOfWeek": "monday",
      "timeOfDay": "09:00"
    }
    ```
  - **Monthly**
    ```json
    {
      "type": "monthly",
      "dayOfMonth": 1,
      "timeOfDay": "04:00"
    }
    ```
  - **Yearly**
    ```json
    {
      "type": "yearly",
      "monthOfYear": "january",
      "dayOfMonth": 1,
      "timeOfDay": "04:00"
    }
    ```

---

### 6. Fulfillment Types Configuration

- Register each fulfillment type as an object in the `fulfillmentTypes` array.

**Properties:**
- key: string (unique identifier)
- label: string (user-facing name)
- fulfillmentData: object  
  - keys: arbitrary field identifiers
  - values: object  
    - label: string
    - valueType: string (e.g., `"string"`, `"enum"`, etc.)
    - valueOptions: object (optional, for enums)

**Example:**
```json
{
  "fulfillmentTypes": [
    {
      "key": "bank_transfer",
      "label": "Bank Transfer",
      "fulfillmentData": {
        "account_number": { "label": "Account Number", "valueType": "string" },
        "bank_name": { "label": "Bank Name", "valueType": "string" }
      }
    }
  ]
}
```

---

**Note on Deprecated Properties:**  
Properties marked as deprecated should not be added to new modules (e.g., `canRequote`, `two_day` strategy, `minimumAmount` in proRataBilling, `coveredItems`, `coveredPeople`). Retain them for old modules only if upgrading legacy configurations; otherwise, do not use.

---

# PRODUCT MODULE CODE GUIDE

How to write product module code, event hooks, and lifecycle functions:

# Root Product Module Code Guide — Technical Summary

---

## 1. Product Module Code Overview

Product module code lets you build custom logic for insurance products on the Root platform. Code runs in a secured Node.js environment and is triggered by API endpoints, lifecycle events, policy alterations, or scheduled intervals. Hooks define key events: quoting, application, policy issue, alterations, claim handling, payments, etc. Actions returned from hooks tell Root which updates or side-effects to perform.

---

## 2. Available Global Functions

### Helper Functions

- **createUuid()**
  - Returns a new UUID string.
- **moment() / momentTimezone()**
  - Returns a moment date object (UTC by default, with timezone support).
- **Joi**
  - Schema validation library (v11.3.4 with Root-specific extensions).
- **fetch(url, options)**
  - HTTP client for API calls (uses node-fetch v2.6.0).
- **QuotePackage, Application, Policy, AlterationPackage, AlteredPolicy, ReactivationOption**
  - Construct objects for their respective hooks.

### Environment Variables

- **process.env.ENVIRONMENT**: 'sandbox' or 'production'.
- **process.env.ORGANIZATION_ID**: organization UUID.
- **process.env.ORGANIZATION_TIMEZONE**: timezone string.
- **process.env.API_TOKEN**: API authentication token.
- **process.env.API_BASE_URL**: Root API base URL.

---

## 3. Quote Hook

### Functions

**validateQuoteRequest(data: object): object**
- Validates quote parameters using Joi schema.
- Returns validation result (validated data or throws error).

**getQuote(data: object): QuotePackage[]**
- Runs business logic to calculate premium/benefits.
- Returns array of `QuotePackage` objects.

### Typical Input/Output

**Input:**  
- `data`: Object containing custom fields required to generate a quote.

**Output:**  
- `validateQuoteRequest`: Joi validation result or throws Error.
- `getQuote`: Array of `QuotePackage` instances.

### Example

```javascript
const validateQuoteRequest = (data) => {
  return Joi.validate(
    data,
    Joi.object().keys({
      age: Joi.number().integer().min(18).max(63).required(),
      life_cover: Joi.number().integer().min(100000*100).max(5000000*100).required(),
      smoker: Joi.boolean().required(),
    })
  );
};

const getQuote = (data) => {
  const premium = calculatePremium(data);
  return [
    new QuotePackage({
      package_name: 'Standard',
      sum_assured: data.life_cover,
      base_premium: premium,
      suggested_premium: premium,
      billing_frequency: 'monthly',
      module: {...data},
      input_data: {...data},
    })
  ];
};
```

---

## 4. Application Hook

### Functions

**validateApplicationRequest(data: object, policyholder: object, quote_package: object): object**
- Validates further app parameters, may compare policyholder/quote.

**getApplication(data: object, policyholder: object, quote_package: object): Application**
- Merges app data with quote data, returns `Application` object.

### Typical Input/Output

- **Input:**  
  - `data`: Extra application info.
  - `policyholder`: Policyholder object.
  - `quote_package`: QuotePackage object.

- **Output:**  
  - `validateApplicationRequest`: Joi validation or throws Error.
  - `getApplication`: `Application` instance.

### Example

```javascript
const validateApplicationRequest = (data, policyholder, quote_package) => {
  return Joi.validate(
    data,
    Joi.object().keys({
      referral: Joi.boolean(),
      referrer_member_id: Joi.string(),
    })
  );
};

const getApplication = (data, policyholder, quote_package) => {
  return new Application({
    package_name: quote_package.package_name,
    sum_assured: quote_package.sum_assured,
    base_premium: quote_package.base_premium,
    monthly_premium: quote_package.suggested_premium,
    input_data: {...data},
    module: {...quote_package.module, ...data},
  });
};
```

---

## 5. Policy Issue Hook

### Function

**getPolicy(application: object, policyholder: object, billing_day: integer): Policy**
- Uses application/module data to assemble Policy.
- Returns `Policy` object.

### Typical Input/Output

- **Input:**  
  - `application`: Application object.
  - `policyholder`: Policyholder object.
  - `billing_day`: int.

- **Output:**  
  - `Policy` object.

### Example

```javascript
const getPolicy = (application, policyholder, billing_day) => {
  return new Policy({
    policy_number: createUuid(),
    package_name: application.package_name,
    sum_assured: application.sum_assured,
    base_premium: application.base_premium,
    monthly_premium: application.monthly_premium,
    start_date: moment().add(1, 'day').format(),
    end_date: moment().add(1, 'year').format(),
    charges: application.module.charges,
    module: {...application.module},
  });
};
```

---

## 6. Lifecycle Hooks

Lifecycle hooks are triggered by platform events (e.g., policy issued, payment failed, claim closed). Each hook is a named function taking a single parameter object and may return a list of actions.

### General Pattern

```javascript
const <hookName> = (params) => {
  // params: depends on event; always contains {policy, policyholder}, sometimes other event data
  // custom logic
  return [ /* actions */ ];
}
```

### Supported Lifecycle Hooks and Their Signatures

Common policy hooks:
- **afterPolicyIssued({ policy, policyholder })**
- **afterPolicyActivated({ policy, policyholder })**
- **afterPolicyLapsed({ policy, policyholder })**
- **afterPolicyCancelled({ policy, policyholder })**
- **afterPolicyExpired({ policy, policyholder })**
- **afterPolicyNotTakenUp({ policy, policyholder })**
- **beforePolicyReactivated({ policy, policyholder, reactivationOption })**
- **afterPolicyReactivated({ policy, policyholder, reactivationOption })**
- **beforePolicyStartDateChanged({ policy, policyholder, billingChange })**
- **afterPolicyStartDateChanged({ policy, policyholder, billingChange })**
- **afterPolicyPaymentMethodAssigned({ policy, policyholder })**
- **afterAlterationPackageApplied({ policy, policyholder, alterationPackage })**

Payment hooks:
- **afterPaymentSuccess({ policy, policyholder, payment })**
- **afterPaymentFailed({ policy, policyholder, payment })**
- **afterPaymentReversed({ policy, policyholder, payment })**

Claim hooks:
- **afterPolicyLinkedToClaim({ policy, policyholder, claim })**
- **afterClaimBlockUpdated({ block_key, policy, policyholder, claim })**
- **beforeClaimSentToReview({ policy, policyholder, claim })**
- **afterClaimSentToReview({ policy, policyholder, claim })**
- **afterClaimDecision({ policy, policyholder, claim })**
- **afterClaimDecisionAcknowledged({ policy, policyholder, claim })**
- **afterClaimClosed({ policy, policyholder, claim })**

Coupon hooks:
- **beforePaymentCouponCreated({ policy, policyholder, newPaymentCoupons })**
- **afterPaymentCouponCreated({ policy, policyholder, paymentCoupons })**
- **afterPaymentCouponCancelled({ policy, policyholder, paymentCoupons })**
- **afterPaymentCouponRedeemed({ policy, policyholder, paymentCoupons })**
- **afterPaymentCouponReversed({ policy, policyholder, paymentCoupons })**

### Example

```javascript
const afterPolicyIssued = ({ policy, policyholder }) => {
  if (policy.shouldBeActiveNow) {
    return [{ name: 'activate_policy' }];
  }
};
```

---

## 7. Alteration Hooks

Alteration hooks enable post-issuing policy amendments via three main functions (all expect a single parameter object):

**validateAlterationPackageRequest({ alteration_hook_key, data, policy, policyholder }): object**
- Validates alteration input, may throw Error.

**getAlteration({ alteration_hook_key, data, policy, policyholder }): AlterationPackage**
- Returns an `AlterationPackage` describing proposed changes.

**applyAlteration({ alteration_hook_key, policy, policyholder, alteration_package }): AlteredPolicy**
- Returns an `AlteredPolicy` with new field values.

### Example

```javascript
const validateAlterationPackageRequest = ({ alteration_hook_key, data, policy, policyholder }) => {
  if (alteration_hook_key === 'add_remove_spouse') {
    return Joi.validate(data, Joi.object({ spouse_included: Joi.boolean().required() }));
  }
  throw new Error(`Invalid hook key`);
};

const getAlteration = ({ alteration_hook_key, data, policy, policyholder }) => {
  if (alteration_hook_key === 'add_remove_spouse') {
    // calculate new premium, etc.
    return new AlterationPackage({
      input_data: data,
      sum_assured: newSumAssured,
      monthly_premium: newPremium,
      change_description: 'Add/remove spouse',
      module: {...policy.module, ...data},
    });
  }
};

const applyAlteration = ({ alteration_hook_key, policy, policyholder, alteration_package }) => {
  if (alteration_hook_key === 'add_remove_spouse') {
    return new AlteredPolicy({
      package_name: policy.package_name,
      sum_assured: alteration_package.sum_assured,
      base_premium: alteration_package.monthly_premium,
      monthly_premium: alteration_package.monthly_premium,
      module: alteration_package.module,
    });
  }
};
```

---

## 8. Scheduled Functions

Automate actions on a policy schedule.

### Configuration

- In `.root-config.json`, define under `scheduledFunctions`:
  - `"functionName"`: Name of the function in code.
  - `"policyStatuses"`: Array of statuses to run for.
  - `"frequency"`: `{ type: "daily"|"weekly"|"monthly"|"yearly", ... }`

### Function Signature

```javascript
const scheduledFuncName = ({ policy, policyholder }) => {
  // logic here
  return [ /* actions */ ];
};
```

### Example

```javascript
const applyAnnualIncrease = ({ policy, policyholder }) => {
  if (isAnniversary(policy)) {
    return [{
      name: 'update_policy',
      data: { monthlyPremium: policy.monthly_premium * 1.1 }
    }];
  }
};
```

---

## 9. Actions Reference

Actions are objects returned from hooks/scheduled functions to be queued by the platform. Always include a `name` property.

### Policy Status Actions

- **Activate policy**:  
  `{ name: 'activate_policy' }`
- **Cancel policy**:  
  `{ name: 'cancel_policy', reason: '<reason>', cancellation_requestor: 'client', cancellation_type: 'Alternate product' }`
- **Lapse policy**:  
  `{ name: 'lapse_policy' }`
- **Mark not taken up**:  
  `{ name: 'mark_policy_not_taken_up' }`

### Update Policy Data

```javascript
{
  name: 'update_policy',
  data: {
    monthlyPremium: newPremium,
    basePremium: someVal,
    billingDay: 5,
    sumAssured: 2000000,
    module: { ... }
  }
}
```

### Debit Policy

```javascript
{
  name: 'debit_policy',
  amount: 100000,
  description: 'Adjustment',
  currency: 'USD'
}
```

### Credit Policy

```javascript
{
  name: 'credit_policy',
  amount: 90000,
  description: 'Refund',
  currency: 'USD'
}
```

### Trigger Custom Notification

```javascript
{
  name: 'trigger_custom_notification_event',
  custom_event_key: 'event_key',
  custom_event_type: 'policy',
  policy_id: policy.policy_id,
}
```

---

## 10. Validation with Joi

### Methods & Patterns

- **Joi.string(), Joi.number(), Joi.boolean(), Joi.object(), Joi.array()**: Base types
- **Custom Root Extensions:**
  - `Joi.date()`, `Joi.string().isoDate(timezone)`: Use org timezone if not present; can specify.
  - `Joi.string().idNumber()`: South African ID validation
  - `Joi.string().imei()`: 15-digit IMEI
  - `Joi.string().digits()`: Only digits 0-9
  - `Joi.string().jsonString()`: Strict JSON
  - `Joi.string().rfcEmail()`: Valid RFC email
  - `Joi.cellphone()`: South African phone numbers
  - `Joi.dateOfBirth().format("YYYY-MM-DD")`: Date of birth format, must not be future

### Example

```javascript
const joiSchema = Joi.object().keys({
  age: Joi.number().integer().min(18).max(65).required(),
  email: Joi.string().rfcEmail().required(),
  id: Joi.string().idNumber(),
  cover_amount: Joi.number().min(10000).required(),
  birthday: Joi.dateOfBirth().format("YYYY-MM-DD"),
});
Joi.validate(data, joiSchema);
```

---

### Summary

- Use hook-specific function signatures (function names & parameter objects per above).
- Always return required object structures (QuotePackage, Application, Policy, AlterationPackage, AlteredPolicy).
- Use SDK helpers for dates, validation, and platform operations (moment, Joi, fetch).
- Return actions as objects with required fields, per structure above.
- Use Joi for all input validation. Throw errors for invalid data.
- Keep function bodies limited to business logic—SDK handles boilerplate and flows.

---

# QUOTE SCHEMA GUIDE

How to build quote schemas using Root Schema Form:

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

---

# APPLICATION SCHEMA GUIDE

How to build application schemas (extends quote data):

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

---

# CLAIM BLOCKS GUIDE

How to configure claim workflow blocks:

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
