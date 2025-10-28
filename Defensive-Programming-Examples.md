Defensive programming examples in this project include:

### 1 Password Validator (Password Complexity)

[Code Location](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/69859d19aff513a970e12b0372556c3b5e829fe0/backend/utils/validators.js#L1)

This Defensive programming example is to test password complexity when signing up for an account. It uses a regular expression to make sure the password has a minimum of 8 letters, at least 1 uppercase letter, 1 lowercase letter, one number, and one special character. 

Examples: 
```js
const goodpassword = "GreatPassword1!";
const badpassword = "badpassword";
```

### 2 Username Validator (Username Complexity)

[Code Location](https://github.com/CSCI-40500-Fall-2025/Course-Chat/blob/69859d19aff513a970e12b0372556c3b5e829fe0/backend/utils/validators.js#L8)

This Defensive programming example is to test username complexity when signing up for an account. It uses a regular expression to make sure the username must be between 3 and 16 characters, can contain letters, numbers, and underscores, and must start with a letter.

Examples:
```js
const goodusername = "johncena1";
const badusername = "112loll";
```