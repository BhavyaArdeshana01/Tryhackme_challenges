# TryHackMe - Complimentary (Writeup)

> **Room:** Complimentary  
> **Platform:** TryHackMe  
> **Category:** AWS / Cloud Security / Cognito Misconfiguration

> **Note:** This writeup is for educational purposes only and does not contain the challenge flag.

---

# Objective

The goal of this challenge is to identify an AWS Cognito misconfiguration that allows unauthenticated users to access a DynamoDB table and retrieve sensitive information.

---

# Steps

## 1. Open the Application

Launch the web application provided by the room.

---

## 2. Inspect the Source Code

Open the browser developer tools (`F12`) and check the page source or JavaScript files.

Look for configuration values such as:

- AWS Region
- Cognito Identity Pool ID
- DynamoDB Table Name

Example:

```javascript
const REGION = "...";
const IDENTITY_POOL_ID = "...";
const TABLE_NAME = "...";
```

These values are useful for understanding how the application communicates with AWS.

---

## 3. Review the JavaScript

The application already contains a function that reads data from DynamoDB.

It normally fetches a single record using a Guest ID.

Instead of requesting one item, modify the logic to scan the entire table.

Replace:

```javascript
getItem()
```

with

```javascript
scan()
```

and print the returned data using:

```javascript
console.log(data.Items);
```

---

## 4. Run the Modified Function

Open the browser Console.

Paste the modified function and execute it.

If the Cognito Identity Pool allows unauthenticated access, the request succeeds and returns all records from the DynamoDB table.

---

## 5. Analyze the Output

The response contains multiple records with additional information that was not shown in the web application.

Example fields include:

- Guest ID
- Password
- Location
- Notes

Review the returned data carefully to locate the information required for the challenge.

---

## 6. Capture the Flag

One of the returned records contains the challenge flag.

Submit the flag to complete the room.

---

# Key Learning Points

- AWS Cognito can provide temporary credentials without user authentication.
- Misconfigured Identity Pools may allow unintended access to AWS resources.
- DynamoDB permissions should follow the principle of least privilege.
- Browser Developer Tools are useful for analyzing client-side JavaScript and discovering hidden API calls.

---

# Tools Used

- Browser Developer Tools
- JavaScript Console
- AWS Cognito
- Amazon DynamoDB

---

# Skills Learned

- Inspecting JavaScript source code
- Identifying AWS configuration values
- Understanding Cognito Identity Pools
- Enumerating DynamoDB data through client-side code
- Recognizing cloud security misconfigurations

---

# Conclusion

This challenge demonstrates how an AWS Cognito misconfiguration can expose backend resources. By inspecting the application's JavaScript, identifying the AWS configuration, and modifying the existing client-side request to scan the DynamoDB table, it is possible to retrieve data that should not be publicly accessible. Proper IAM permissions and secure Cognito configuration are essential to prevent this type of vulnerability.
