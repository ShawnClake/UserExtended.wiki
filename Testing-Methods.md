# Front to Back Testing Procedure
Follow the steps in order.

## The following tests migrations and console

### Fresh Install
* Remove all users from the users table
* Remove all entries in users_groups and user_groups
* Run `php artisan plugin:refresh clake.userextended`

### Artisan
* Create an arbitrary plugin `php artisan create:plugin test.tests`
* Test scaffolding `php artisan create:module test.tests` Expected: Create's a templated Moudle.php file for the test.tests plugin

## The following is preformed with empty UE tables to see if it breaks

### Components
* Test search results
* Test profile pages
* Test random user list

### Backend
* Test loading the Role Manager
* Test editing a group
* Test UserExtended Settings Page

## The following is preformed to test filling UE tables for the first time

### Components
* Test registering a single user, logging in, updating their settings, and logging out
* Test viewing their profile and leaving a comment on their own profile. Do relative timestamps work?

### Backend
* Test creating 1 role in RoleManager and assigning it to many different groups as well as editing it.
* Test creating 1 additional group and editing it

## The following is preformed to test interactions between tables and different rows in tables

### Components
* Register an additional 3 users. Try logging in, logging out, and updating. Does the users table show the settings and properties correctly?
* Try visiting each users profile as other users. Try adding users as friends and then leaving comments on other users profiles. Are the timestamps correct?
* Try deleting friends
* Try displaying user lists and friend requests

### Backend
* Create many roles
* Try assigning users to groups and unassigning them from groups.
* Assign the new roles to groups.
* Assign users to those new roles and then remove users from the group. Does it break or are they removed from the role as well?

_Testing version 0.1_