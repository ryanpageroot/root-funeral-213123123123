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