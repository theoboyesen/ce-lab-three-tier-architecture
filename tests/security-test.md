# Security Test

## Tests

### 1. Direct Access to App Tier

* Attempt: curl private IP
* Expected: FAIL

### 2. Direct Access to Data Tier

* Attempt: nc 3306
* Expected: FAIL

### 3. App → Data Communication

* From app instance: connect to DB
* Expected: SUCCESS

Result: PASS
