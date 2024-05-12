I'll be enlisting several test cases that we should be testing our application against. I will also be writing the results of different test here.

### Glossary:
**User**: Any one of a player, a jury, or a coach.

## Test Cases

1. Database managers and users should be able to login to their accounts using their credentials (username and password.). Make sure application doesn't break when incorrect credentials are entered.
2. Database managers shall be able to add new Users (Players/Juries/Coaches) to the system. Make sure invalid inputs does not break the application. For example already existing usernames.
3. Database managers shall be able to update stadium name.
4. Coaches shall be able to delete match sessions by providing session ID.
5. Coaches shall be able to add a new match session.
6. Coaches shall be able to create a squad for his/her newly created session.
7. Coaches shall be able to see a list of all existing stadiums names and their countries.

## Test 1 (12.05.2024 - 15.45 PM)
**Case 1**: I tested one instance of every user type and a database manager and all of them can login with their credentials. When incorrect credentials are entered there is no error message displayed but that is not a requirement anyways.

**Case 2**: I created a new player with the following properties
- username: deniz
- password: deniz123
- name: Deniz
- surname: Demir
- date_of_birth: 12.05.2024
- height: 180
- weight: 80
- position: 1, 3
- team: 0, 4

Observed the following bug: Upon redirection to database manager page, there is a red 'None' text displayed. Solved the buy not stringifying the error object if it is None.

Tried to add the user a second time and observed error message username already exists.

Tried to add player with username 'Bob' and observed the message username already exists in database managers table.

Also made sure that the new user can login.

Everything seems ok.

Fixed the same red 'None' bug for juries and coaches as well.

Tested duplicate username cases and login as well.

Everything seems ok.

Tested the same cases for coach. Bug occured. When a new coach is added and they don't have a team we cannot read the query result directly without None check. Fixed it.

Everything seems ok.

** Case 3 **: I changed the name of a stadium and it worked. Red 'None' error occured. Fixed it easily enough.

** Case 4 **: I deleted a session and made sure it wasn't offered as one of the deletable matched anymore.

** Case 5 **: I created a new match session. Then created another and observed match sessions cannot overlap message displayed. Everything seems ok.

** Case 6 **: Trying to create a squad with with fewer than or more than 6 players cause an alert to be displayed. Also when a player is added added with a position they are not registered to, an error message for that player is displayed. When I enter valid positions for the selected players page reloads without an error and that sessions is not listed among the sessions that the coach can create a squad for. Everything seems ok.

** Case 7 **: Coaches can see available stadium and even if a stadium name is changed by a database manager, the new name is displayed. A-ok.






 