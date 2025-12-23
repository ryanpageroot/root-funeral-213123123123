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