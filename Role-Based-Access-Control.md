# RBAC is the idea of assigning system access to users based on their role in an organization.
We assign roles to each user and those roles specify what actions a user is allowed to take in our system. This allows to lay out specific permissions for each role, such as who can read/write files in a controlled file. 

## We can easily adjust permissions for all users with the same role.
By setting a role, such as admin vs student, we can modify all the users within that role. We can also add multiple roles to a single user. This makes it easy to control who has access to what in our system and maintain some security. 

## RBAC vs ACL
Role Based Access control differs from Access Control lists in that we can set specific actions and permissions with RBAC where as ACL requires broad sweeping access to files, but will not allow us to control how that file may be changed. With RBAC we can specify exactly what actions and changes are allowed based on roles.  