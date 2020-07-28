Welcome to the FoodLogApp wiki!

The **FoodLogApp/kCal App** is a web app, which allows the user to add Food and the nutrients the food item follows. In this app you can add multiple food items which are saved and registered in a Database. You have features like updating the entry in database and also a way to delete entries in the database. 

This application was built with the help of a web framework called **Flask**, flask provides you with tools, libraries and technologies that allow you to build a web application. It is a framework which does not have any database, hence there was a database used in this project called **SQL Alchemy**,it is a library that facilitates the communication between Python programs and databases. Flask is primarily based on python 3, therefore the project was created using python 3. Python is a easy, it is a reliable languages with more productivity than its family members C++ and Java. 

This file has 4 main components that come together to create the application. The main file which is the application **app.py** found in the primary directory of the repository, this file initializes all the objects and methods which are needed to process the requests from the web app. Then comes the note.db file which is the database file produced using SQL Alchemy this stores all the data which is processed by the app.py file found in the primary directory. Then are the html files which are used on the web app to create a UI which collects data in the form of a website, data is entered on this web page is sent to app.py and then displayed once processed. These files can be found under **templates** folder. The **static** folder contains the CSS file which produces the flair for these web pages. There is a **class diagram** included in the repository, it is an .svg file.

**User Stories**

1)As a user app helps me keep track of what I eat in a day.

2)The Limit and Limit Status helps me remind myself of the calories I need to in take.

3)As a user the update function helps me correct myself if I have input a wrong entry.

4)The delete function is useful to delete entries that are old and not accurate.

**Some pointers to the developers working on this project.**

-If creating a new html page use the base html structure to create the new html, this reuses the code and saves time and memory.

-Working on adding new features, refer to the existing methods to get a idea of how the database works and how flask connects with it.

-Understand how the database works if working with it.

**Future for the app**

A login page with a user id and password, which will protect data and make it specialized for users.

**There are tests that can be run manually on the web app**

**install pip flask to run the app**

 pip install Flask

if needed

 pip install Flask-SQLAlchemy


**Test 1:**

Using the features of the app, the function ** Add Items** can be used to add entries.

* -Using the given input boxes enter a Food Item and with its given nutrients.

**Eg.** 
* Food: Pizza
* Carbohydrates: 400
* Proteins: 75
*  Fats: 100
* and then click on **Add Items**.

**Expected Output:**

App responds with a display of what you have entered, with the Total Calories consumed during that meal.

**Test 2:**

Using the features of the app, the function **Delete** can be used to eliminate an entry made

* -Click on the delete button given under the features tab.

**Expected Output:**

The display with information entered before will be deleted, and will no longer be displayed.

**Test 3:**

Using the features of the app, the function **Update** can be used to change the information of an entry made

* -Using the instructions from Test 1 add an food item on the app.
* -Once added, Click on the Update button.
* -This redirects you to a different page where the current values of the specific inputs are shown.

* **Eg.**
* Food: Burger
* Fats: 50
* -Using the input space you can enter a different value for everything

* **Eg.**
* Food: Fruit(entered)
* Fats: 10(entered)
* -Once,changed Click on the button labeled Update.

**Expected Output:**

This process should redirect you to the home page with the changes made to the specific entry. If changes made to the nutrients it also changes the calories consumed.
* **Eg.(Completed)**
* Displays the changes made
* Food: Fruit
* Fats: 10
