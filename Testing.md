## Project evaluation testing

Assumptions: alice, bob, charlie, admin are already created

### A user related to another user
**Follow another user**:
1. Login as bob
2. click on the feeds icon next to Logout button on the top nav bar (right corner)
3. The feeds sidebar is displayed
4. click on the edit following button
5. in the search box, type 'alice' and press the search button
6. user 'alice' is displayed under the search box
7. click on 'alice'
8. user 'alice' is added to the list of following
9. all activities performed by alice (such as creating a project, saving a markdown, editing a project ) start showing up in your feeds

---

### A user searches for list of domain objects that match a criteria
**Search for icons**:
1. Go to the home page. http://writeme-md.herokuapp.com/
2. In the editor, click on the 'Insert Image/Video' button (4th button from the right)
3. In the modal dialog, click on the icon tab
4. In the search box, enter a suitable search term (eg: 'car', 'phone')
5. A list of available related icons are displayed

---

### A user views details of a particular domain object listed in the search results
**Search for icons**:
1. From previous search results, click on an image
2. A detailed preview of the image is displayed
3. A list of available sizes of the image is shown as a dropdown below the image
4. The user can also select custom size and resize the image by dragging on the corners
5. An optional title for the image can be specified 
6. click on the Ok button at the bottom right corner of the modal to insert the image into the editor

**Search for users Git Repositories**:
1. LOGOUT OF EXISTING TESTING ACCOUNT !!!IMPORTANT!!!
2. Once logged out, click on the login with Github button (button next to login button at the top right corner of nav bar)
3. You will be prompted to login to github and also to allow access to the WriteMe-md git app
4. Upon redirect to home page, click on the 'Commit to Git' button on the bottom right corner
5. To search and list all your repositories, click on the repository dropdown button
6. A list of ur current repositories are displayed
7. DO NOT PROCEED FURTHER AS CLICKING ON THE COMMIT WILL overwrite your existing README.md file in the selected repository 

### A user views all domain objects related to the user
**View user's projects**:
1. Login as 'alice'
2. Click on the 'Projects' link in the nav bar
3. A list of projects that bob is a part of is displayed
4. Clicking on the project item will open the corresponding markdown editor for the project

---

### A user views all other users related to the user
**View fellow project members and admins**:
1. Login as 'alice'
2. Click on the 'Projects' link in the nav bar
3. A list of projects that alice is a part of is displayed
4. Click on the gear icon to view the details of the project
5. Expand the 'Users' section
6. A list of other users who are also part of the project are displayed

---

### A user related to a domain object
**Save markdown**:
1. Login as 'alice'
2. Click on the 'Projects' link in the nav bar
3. Click on any project to open it in markdown editor
4. Make some changes to the markdown
5. Click on the save button at the footer (bottom-right)
6. Markdown is saved

---

### A domain object related to another domain object
**Project and Markdown file**:
Each project is related to a markdown file. A markdown file is created automatically when a project is created. 
Each project has a 'Open in Editor' button at the top right corner of the project details page which will open the corresponding markdown file for the project

1. Login as 'alice'
2. Click on the 'Projects' link in the nav bar
3. Click on the gear icon of any project
4. The project details page is opened
5. Click on the 'Open in Editor' button to view, edit and save the corresponding markdown file

---

### An admin creates a user
1. Login as 'admin'
2. Click on the 'Admin' link  in the top nav bar
3. Click on the 'Users' tab
4. Enter a username and password in the 'New User Name' and 'New User Password' text box
5. Click on the + plus on the left side
6. The user is created

---

### An admin lists all users
1. Login as 'admin'
2. Click on the 'Admin' link  in the top nav bar
3. Click on the 'Users' tab
4. A list of all available users are displayed

---

### An admin edits/updates a particular user
1. Login as 'admin'
2. Click on the 'Admin' link  in the top nav bar
3. Click on the 'Users' tab
4. From the list of users, click on any of the user
5. The user's profile page is displayed
6. Make changes to the fields and click the 'update' button

---

### An admin removes a user
1. Login as 'admin'
2. Click on the 'Admin' link  in the top nav bar
3. Click on the 'Users' tab
4. From the list of users, click on the - button to the left of any user to delete the user