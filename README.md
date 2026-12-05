# EXPERIMENT 4
# ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS

## OBJECTIVE

To identify storage assets in AWS S3 identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

---

## SOFTWARE / CLOUD SERVICES REQUIRED

- AWS Account
- Web Browser
- Internet Connection

### Cloud Services Used

| Cloud Platform | Storage Service |
|---|---|
| AWS | Amazon S3 |

---

# PART A — AWS S3 STORAGE ASSESSMENT

## STEP 1: LOGIN TO AWS

1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for S3.
4. Select Amazon S3.

## STEP 2: SELECT THE S3 BUCKET

1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record the following details:
   - Bucket Name
   - AWS Region
   - Number and Type of Objects

### Screenshot:

<img width="1533" height="732" alt="image" src="https://github.com/user-attachments/assets/8f187736-a230-49cc-b0c8-fbd7caa0b840" />


## STEP 3: CHECK BLOCK PUBLIC ACCESS

1. Open the S3 bucket.
2. Select the **Permissions** tab.
3. Locate Block Public Access (bucket settings).
4. Check the Block All Public Access configuration.

**Record:**
- ON → Secure configuration.
- OFF → Potential public-access risk.

### Screenshot:

<img width="1517" height="726" alt="image" src="https://github.com/user-attachments/assets/8c87770d-4819-4580-a440-2ae8017d3ec5" />

## STEP 4: CHECK BUCKET VERSIONING

1. Select the **Properties** tab.
2. Locate Bucket Versioning.
3. Record whether it is Enabled or Disabled.

**Security Purpose:**

Versioning helps recover previous versions of objects after accidental deletion or modification.

### Screenshot: Bucket Versioning
<img width="1510" height="726" alt="image" src="https://github.com/user-attachments/assets/0212ea28-74d4-451d-aec5-1039ea615ad8" />

## STEP 5: CHECK DEFAULT ENCRYPTION

1. Stay in the Properties tab.
2. Locate Default Encryption.
3. Record the encryption type.

**Possible Configurations:**
- SSE-S3
- SSE-KMS
- DSSE-KMS

**Security Purpose:**

Encryption protects stored data from unauthorized disclosure.

### Screenshot: Default Encryption
<img width="1516" height="727" alt="image" src="https://github.com/user-attachments/assets/6d7771ce-cee3-4414-b3e0-c69c3b135a31" />

## STEP 6: CHECK BUCKET POLICY

1. Select the Permissions tab.
2. Locate Bucket Policy.
3. Check whether a bucket policy exists.

**Record:**
- Policy Exists
- No Policy

**Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

### Screenshot: Bucket Policy Section
<img width="1516" height="725" alt="image" src="https://github.com/user-attachments/assets/aa59922d-ddc8-483c-88ab-e005ae81a0cf" />

## STEP 7: CHECK OBJECT OWNERSHIP AND ACL

1. In Permissions, locate Object Ownership.
2. Record the current configuration.

**Recommended Configuration:**

Bucket Owner Enforced.

This means:
- ACLs are disabled.
- Objects are owned by the bucket owner.
- Access is controlled using policies.

### Screenshot: Object Ownership
<img width="1531" height="862" alt="image" src="https://github.com/user-attachments/assets/68668cfc-18a9-41e0-a994-389e44c24da6" />

## STEP 8: CHECK SERVER ACCESS LOGGING

1. Go to the Properties tab.
2. Locate Server Access Logging.
3. Record whether it is Enabled or Disabled.

**Security Purpose:**

Logging helps investigate suspicious or unauthorized access to the bucket.

### Screenshot: Server Access Logging
<img width="1535" height="730" alt="image" src="https://github.com/user-attachments/assets/1aa5816b-d37e-4716-98dc-939e43822d4b" />

---

# PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

## RISK FORMULA

**Risk Score = Likelihood × Impact**

### Likelihood Scale

| Score | Description |
|---|---|
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

### AWS Risk Assessment Table

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation |
|---|---|---|---|---|---|---|---|
| S3 Bucket | Versioning Disabled | Accidental/Malicious Data Deletion | 3 | 4 | 12 | High | Enable Versioning |
| S3 Bucket | Access Logging Disabled | Difficult Investigation of Unauthorized Activity | 3 | 3 | 9 | Medium | Enable Appropriate Logging |
| S3 Bucket | Public Access Enabled | Unauthorized Data Access | 4 | 5 | 20 | Critical | Enable Block Public Access |
| S3 Bucket | Weak Access Permissions | Unauthorized Modification/Access | 3 | 4 | 12 | High | Apply Least Privilege |

**Note:** Students must use their actual AWS configuration while preparing the final risk assessment table.

---

# PART C — FINAL RISK SUMMARY

The following table summarizes the major risks identified during the assessment.

| Cloud Asset | Major Risk | Risk Level | Mitigation |
|---|---|---|---|
| AWS S3 Bucket | Versioning Disabled | High | Enable Versioning |
| AWS S3 Bucket | Logging Disabled | Medium | Enable Appropriate Logging |

---
# RESULT

The storage assets in AWS S3 were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
