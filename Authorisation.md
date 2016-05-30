using package laravel-permission.  Allows us to assign “roles”.  Roles have permissions, service layer code will check user has appropriate permission to execute action.

## Notes

### Roles around membership state
* Awaiting Approval
* Awaiting Payment
* Young Member
* Current Member ->book tools
* Ex Member

### roles around teams
* Membership Team
* Snackspace Team
* Network
* Software
* Trustees 
* Finance

* Full Admin
* Return Officer ->can download members email list

### Roles for special stuff
* Special Access //bizspace, cleaners, events

### Roles around tools
* Laser user -> can use laser -> can open laser room door
* Laser inductor -> can use laser, can induct laser, 
* Laser maintainer -> can use laser, can induct laser, can maintain laser


Auth::user->can('use tool ' . $tool->name);

Auth::user->can($tool->use_permsison);

'tool'
* id
* name
* use_permsison
* induct_permision
* cost

'roles'
* id
* name
* timestampts()
* update_team_email
* should_not_be_revoked
