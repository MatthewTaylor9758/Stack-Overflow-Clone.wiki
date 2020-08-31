The react components will have the following structure:
```
Root
  BrowserRouter
    Provider
      App
        NavBar
        Main/Form
          SideNavBar
          QuestionAndAnswers
          SideBar
        Footer
```
The following Routes will be capable of being rendered:

1. '/login'
  This is the login page that the users will see upon initial load
<ul>
<li>Form</li>
</ul>
2. '/signUp'
  This is the page a user can click on to sign up
<ul>
<li>Form</li>
</ul>
3. '/profile'
  This is the user's main profile page
<ul>
<li>NavBar</li>
<li>Main</li>
<li>Footer</li>
</ul>
4. '/mainPage'
  This is the main page where the user can view questions asked.
<ul>
<li>NavBar</li>
<li>Main</li>
<li>Footer</li>
</ul>
5. '/askQuestion'
  This is the page that will render when a user clicks the 'Ask Question' button.
<ul>
<li>NavBar</li>
<li>Main</li>
<li>Footer</li>
</ul>
