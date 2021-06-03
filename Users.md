# User
A User account is based on a unic email address. Identification is made using a hashed password.
There is currently no way to share resource across User Accounts. :-( (was the purpose of "permissions" attribute on [Flows](Flow) but the feature is deprecated)

## Profile Role
By default _t6_ is implementing only the role "free" which is having a quota limit on creating resources.


| Resources        |     Quota for `free` users     |
| ---------------- | ------------------------------ |
| objects          | 1                              |
| flows            | 1                              |
| rules            | 1                              |
| tokens           | 1                              |
| snippets         | 2                              |
| dashboards       | 1                              |
| uis              | 2                              |
| api calls        | 9999999                        |
