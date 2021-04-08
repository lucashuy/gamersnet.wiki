# User story #1; Sign Up:
**Scenario**: User registers for an account with valid data
> Given I’m in the role of guest user

> When I open the Register page

> Then the system shows me the Create an account form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with a valid username

> And I fill in the “Password” field with my password

> And I click the “press me” button

> Then the system should create an account/profile for me

> And the system shows the home page of Gamersnet indicating a successful login

# User story #2; Login:
**Scenario**: User logs in to their account with their credentials ( Username: JayDemo, Password: demo )
> Given I’m in the role of a registered user

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

# User story #3; Change Password:
**Scenario**: Logged in user can change their password
> Given I’m in the role of a logged-in user

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

> When I click on Profile, and then on edit profile

> The system shows the component to change the password form containing “Old Password”, “New Password” fields which are required

> When I fill in the “Old Password” field with my old password

> And I fill in the “New Password” field with my new password

> And I click the “change password” button

> And the system shows a successful change in the password if your passwords are valid and correct

> To confirm, click on Logout and then log in using the new password

> the system shows the home page of Gamersnet indicating a successful change in password

# User story #4; Profile Avatar:
**Scenario**: User logs in to their account to change avatar
> Given I’m in the role of a registered user

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

> When I click on Profile, and then on edit profile

> The system shows the component to select an image which should be 256 X 256 pixels or smaller

> And I click the “select image” button to select an image from my gallery

> And then click on upload to change the picture to the selected one

> then the system shows the updated avatar in that component itself

# User story #5; Post Creation:
**Scenario**: User logs in to their account with their credentials ( Username: JayDemo, Password: demo ) to create a Post
> Given I’m in the role of a registered user to create a post

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

> When I click on Post

> Then the system shows me the Login to Gamersnet form containing “Add Game Name”, “Description”, “num of Players”, “location”, "duration", "select ad date" fields which are required

> When I fill in all the fields with valid data

> Then I click Post to create a post

> And the system redirects you to the home page of Gamersnet, which further shows the post that you created

# User story #5; Post Creation:
**Scenario**: User logs in to their account with their credentials ( Username: JayDemo, Password: demo ) to create a Post
> Given I’m in the role of a registered user to create a post

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

> When I click on Post

> Then the system shows me the Login to Gamersnet form containing “Add Game Name”, “Description”, “num of Players”, “location”, "duration", "select ad date" fields which are required

> When I fill in all the fields with valid data

> Then I click Post to create a post

> And the system redirects you to the home page of Gamersnet, which further shows the post that you created# User story #5; Post Creation:
**Scenario**: User logs in to their account with their credentials ( Username: JayDemo, Password: demo ) to create a Post
> Given I’m in the role of a registered user to create a post

> When I open the Login page

> Then the system shows me the Login to Gamersnet form containing “Username”, “Password” fields which are required

> When I fill in the “Username” field with my registered Gamersnet username

> And I fill in the “Password” field with my password

> And the system shows the home page of Gamersnet indicating a successful login

> When I click on Post

> Then the system shows me the Login to Gamersnet form containing “Add Game Name”, “Description”, “num of Players”, “location”, "duration", "select ad date" fields which are required

> When I fill in all the fields with valid data

> Then I click Post to create a post

> And the system redirects you to the home page of Gamersnet, which further shows the post that you created





