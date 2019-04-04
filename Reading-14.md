# Access Control (ACL)

## Role-Based Access Control (RBAC)
### What is RBAC?
* RBAC is a secure method of restricting account access to authorized users. 
* This method enables account owners to add users and assign roles. 
* Each role has specific permissions that Rackspace has defined. 
* RBAC enables users to perform actions based on the scope of their assigned roles.

### Why implement RBAC?
* RBAC gives customers a greater degree of control over cloud resource use, with an additional layer of system security.

### What types of users does RBAC have?
* Account owner - The account owner is the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner.
* Account user - The account user is a user who has been added by the account owner and has been assigned to specific product or account roles.

### What actions are restricted to the account owner?
#### The account owner is the only user who can perform the following actions:
* Create new users, modify existing users, and delete users.
* Make changes to contacts, including the billing contact.

### What is a role?
* The term role describes the level of access that is associated with a user’s account. RBAC limits risk by ensuring that users do not have access to features that extend beyond their areas of expertise or responsibility.
* A role can grant access to all of the resources relating to a single product or to multiple products. 

### What roles are available through RBAC?
#### Multiple-product roles
* Full Access - The Full Access role has permissions to create, read, update, and delete resources within multiple designated products.
* Read-only Access - The Read-only Access role has permissions to view resources within multiple designated products.
#### Custom roles
* Product:admin - The Product Admin role has permissions to create, read, update, and delete resources for the designated product.
* Product:creator - The Product Creator role has permissions to create, read, and update resources for the designated product. This role cannot delete a resource. All destructive actions are prohibited.
* Product:observer - The Product Observer role has permissions to read given resources for the designated product. This role is read-only.
#### Account roles
* Billing:admin - The Billing Admin role has permissions to create, read, update, and delete billing and payment resources for the designated product.
* Billing:observer - The Billing Observer role has permissions to read billing and payment resources for the designated product. This role is read-only.