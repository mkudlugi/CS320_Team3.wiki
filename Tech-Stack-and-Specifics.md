# Our Frameworks
Frontend: React

Backend Server: Flask

Database: MongoDB

Hosting Service: AWS

Each of these frameworks has a section below, and a brief deep dive into the specifics of our code.

## React
We are using React in order to leverage its power for our frontend development. React components allow for an organized file structure and advanced frontend functionality that is easily imported. React also has helpful functions for integration with the backend.

### The Code
At this point it is important to note that we are using Axios as an HTTP client in order to make requests to our Flask server.

'front_end/src/App.js' is the powerhouse that drives the entire application. It manages and connects the different components together to create one coherent application. It uses react-router to display components at different URLs as well as importing a major CSS file that makes the site look pretty.

Diving into our React components in `front_end/src/Components`,
* `Basic_Comp` is simply a skeleton component that has been setup and used by our team to help members that are less familiar with React/JavaScript in the task of creating components.
* `SearchBar` is the component we are using to create the search bar at the top of our main page. From here you will be able to select criteria to search by, use a text field to enter what you're searching for, a 'Select All' button to select all the systems, and a 'Download Selected' button to download the set of files that are selected.
* `mainPage` is the component we are using to display the main aspect of our app. This page is responsible for displaying our table of systems, specifying the fields of the systems we want in the table, and dealing with the pagination of our systems to make it more approachable for both the user and the performance.

## Flask
We are using Flask to be our Python-powered server for our project. We switched from Django to Flask because of its simple file structure and fast setup.

### The Code
Anything important to our Flask app can be found in the `m320_flask` folder. Here you can see a file called `app.py`. This file basically holds all of the Python code for our Flask app. Here, we pair our server to MongoDB collection of JSON files, specify our app's routes, and make queries to MongoDB to facilitate the functionality of our routes. We have detailed comments for each section of this file, including comments that specify the purpose for each route. The routes important to the user will be
* `/all` returns all the documents if no parameters are entered. This allows the user to browse the stored systems, with pagination.
* `/tenants` allows the user to search for systems by tenant. This supports both regex and strict searching, meaning that you can search for tenants that contain a certain string, or tenants that exactly match that certain string.
* `/serial` allows the user to search for systems by serial number. This supports strict searching, meaning that with input of "100", systems with serial numbers beginning with "100" will be returned, but not all systems containing "100".
* `/date` allows the user to sort systems by their "date" field.
* `/search` allows the user to search the systems by entering any string that may be a value for one of the system's fields. This search is not case sensitive. This is a strict search, meaning that the search will not return matches that contain the text entered by the user, but rather matches that have strings/words that exactly match the string entered by the user. Example: input="mad", output will include "Mad Dog" and "Dog Mad" but NOT "mad1" or "Madeline".

In addition to this main `m320_flask/app.py` file you will also see some files that are used by AWS in order to deal with the hosting side of things. We have a folder named `virt` which houses the virtual environment, `.ebignore` which directs Elastic Beanstalk to ignore the virtual environment, and we have `requirements.txt` which instructs Elastic Beanstalk on the dependencies that Flask will require to run properly. 

## MongoDB
MongoDB has been our choice for the database due to its amazing compatibility with JSON file data. It's a document-oriented NoSQL database that includes query functions that make it easy to get information from JSON files, which is basically our overall goal! MongoDB is also scalable for better performance on larger scales, able to handle all of HPE's data. It's also schema-less, allowing for flexibility in the format of the JSON data to be dealt with.

We have developed a Python script that populates our database with the JSON data that we have, titled `insertJson`. It can be used to further populate the database with future data dumps. Our collection of JSON call-home files is titled `handler`. Our database is currently being hosted on a secured EC2 instance.

## AWS
We are utilizing AWS in order to host Flask and MongoDB. Flask is currently being hosted on Elastic Beanstalk and MongoDB has been hosted and secured on an EC2 instance. 

Elastic Beanstalk allows us to update our stack through a complex set of tools that Amazon created. Elastic Beanstalk also allows us to monitor the health, including looking at logs and checking the status, of our application and rollback to previous working versions. We leverage EC2 to host our MongoDB. EC2 provides us with a linux container that persists on the Amazon tech stack and allows us to access our data remotely and securely.