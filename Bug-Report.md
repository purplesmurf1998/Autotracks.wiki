# Sprint #5
## 1. Staff account permissions appear modified even when cancelling #22

### **Description:**

When updating the permissions for a staff account, if you cancel the "updated" permissions will stay unless you refresh the page. They don't actually get saved in the backend put in the frontend they appear to have changed for the user.

### **Steps to reproduce:**

1. Log in as an admin account
2. Go to dealership and select one
3. Select a user to modify
4. Click on "Edit account details"
5. Modify the permissions by either changing the role or toggling on/off specific permissions
6. Click Cancel
7. You'll see the modified permissions list appear in the user details instead of the old ones.

### Priority
Medium

## 2. Management staff account can edit their own permissions #27

### **Description:**

A staff account with the proper permissions is capable of modifying the permissions for their own account. This is discouraged and should be disabled since you don't want a user to accidently change their permission and they don't have access to fix their mistake anymore.

### **Steps to reproduce:**

1. Log in as a staff account with edit users permission
2. Navigate to the dealership details page
3. Select the account that is currently logged in
4. Click on "Edit account details"
5. Modify permissions to remove "View dealerships" and "Modify users"
6. Refresh page

### Priority
Low