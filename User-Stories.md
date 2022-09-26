#User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the splash page.
      * So that I can easily log out to keep my information secure.

## Classes
* As a logged in user, I want to be able to create a class. 
  * While on my ``/dashboard`` page:
    * I can open up my dashboard where there will be able button to create my class
      * So that I can organize my decks

* As a logged in user, I want to be able to read my classes.
  * While on my ``/dashboard`` page:
    * I can open up my dashboard where I will be able to see all the classes that I have created.
      * So that I can easily access and navigate between my different classes.

* As a logged in user, I want to be able to view a specific class.
  * While on the ``/dashboard/:classId`` page:
    * I can view details about a class
      * So that I know what the class is about
    * I can view decks associated with this class
      * So that I can interact with a specific deck


* As a logged in user, I want to be able to update a class that I already have created.
  * While on my ``/dashboard/:classId`` page:
    * I can click a button that will show an input 
      * So that I can update information about the class

* As a logged in user, I want to be able to delete a class that I have created.
  * While on my ``/dashboard/:classId`` page:
    * I can click a button that will give me the option to delete a class
      * So that I can delete a class that I no longer need

## Decks


