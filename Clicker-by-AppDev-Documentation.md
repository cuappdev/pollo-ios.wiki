Welcome to Clicker by [Cornell AppDev](http://cornellappdev.com)! Below you can find our project's documentation.

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Models](#models)
    * [Views](#views)
    * [Controllers](#controllers)
    * [Other Classes](#other-classes)
    * [External Services](#external-services)

---

### App Design

#### Objective
Connect professors and students unlike EVER before. 

#### Audience
The Clicker app is a two-sided application. On one side, students will be using the app to respond to questions in class, while on the other side professors will be asking questions in class.

#### Experience
Experience here

[Back to top ^](#)

---

### Technical

#### Models
* User
     | Name     | Type      | Description                                            |
     |----------|-----------|--------------------------------------------------------|
     | id       | String    | Unique identifier for each user.                       |
     | netID    | String    | Unique, university-generated identifier for each user. |
     | name     | String    | Name of each user.                                     |
     | courses  | [Course]  | Courses that a user is either a student/professor in.  |
     | lectures | [Lecture] | Lectures that a user has participated in.              |
 * Class 
	* ID
            * Professors: [Users] - Array of user objects representing the users who are professors
	* Students: [Users] - Array of user objects representing the users who are students
	* Class Name/Code: String - e.g. “CS 2110 - Obj Oriented Programming...”
 * Session
	* Question
	* Type
	* Answers
	* Correct Answers
	* Time Limit 
	* Number of Responses

#### Views
 * CourseTableViewCell: Used in the HomeViewController to display a current course.
 * SessionTableViewCell: Used in the CourseViewController to display a past session. 

#### Controllers
 * TabBarController: Used to implement a tab bar navigation flow.
 * LoginViewController: Used to allow users (students and professors) to login.
 * HomeViewController: Used to display all live sessions and current courses. 
 * CourseViewController: Used to display all past sessions for a given course.
 * LiveSessionViewController: Used to answer questions in class. Includes question, answers, timer, submit, etc. 

#### Other Classes
 * Lecture Socket Delegate: Incoming and outgoing lecture messages

#### External Services
 * [Socket.io](https://github.com/socketio/socket.io-client-swift): Used to manage sockets.
 * [SnapKit](http://snapkit.io/docs/): Used for some AutoLayout magic.
 * [Fabric](https://get.fabric.io/?utm_campaign=discover&utm_medium=natural): Used to track every move of our users. 
 * [Google Sign In](https://developers.google.com/identity/sign-in/ios/): Used to seamlessly sign in users. 

Check out [Issues](https://github.com/cuappdev/clicker-ios/issues) to see what we are working on!

[Back to top ^](#)