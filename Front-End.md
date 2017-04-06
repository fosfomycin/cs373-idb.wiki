CollegeDB's structure for the front-end mainly involves everything inside the static folder which includes our template folder, partials folder, js (javascript) folder, fonts folder, and the css folder. 

## **Template Folder:** 
* index.html: it imports all of the libraries that we need. For example, AngularJS and Bootstrap, and also files that we use like css stylesheets, fonts, factories, and etc. The index page also is the base template of our home page. 

## **Partials Folder:**
* about.html: displays all the team members information. It includes our team name, GitHub profile pictures, our names, commit count, issue count, unit tests, our own responsibilities, a short bio about ourselves, a section for the sum for our commits, issue, and tests, a section for all the tools we have used, a section for our project related links, and a section of how we got our data. All of the details about the team members are mainly hard coded in now because we decided that using a factory takes too many calls and does not need to be dynamic, so having it hard coded will make it more consistent. It now includes a button for running our unit tests. It will display how many test cases passed and how many have failed.
* search.html: this page will be our search page that can filter through results as well, but for now, it is only a template of what we will want it to be. We have added pictures on aesthetic places students could possibly study at and slideshows through them.
* degrees.html, states.html, universities.html: these files are very similar in function and design, being that each of the pages displays tables of all the details relating to each of the pillars. These files are now adjusted to take in the new attribute names given by our own API. 
* degreeSpecific.html, stateSpecific.html, universitySpecific.html: these files make the pages when a specific university, degree type, or state is clicked. Each page has links to one of the other pages so it will be linked within each other among the pillars. Similarly, these files have been updated to our own API attributes now shows a Google Maps of where the respective University is located on the live map. 

## **Javascript Folder:** 
* factory.js, controller.js, app.js: these files are the main .js files that we add onto and work with.
  * factory.js: stores all the factories to fetch functions defined in the factories. There are many fetch calls to our API using the $http.get method. This file used to have many hard coded data to mimic what we needed for a database to test our tables. However, after implementing our database, this file is much cleaner in getting what we need. There is at least one factory for each table .html file along with an issue tracker factory, github factory, and an about factory. 
  * controller.js: stores all the controllers that defines the scope what the controller can view and for the .html files to use. There is at least one controller for each .html file. This file now does a lot of the handling of packaging the data that is going to be handed off to the html files. The new attributes of our own API is also in play. A lot of the sorting and adding attributes are done in this file. 
  * app.js: this file handles all the routing when switching between webpages. To control the routing, the urls are defined of where the links will go once clicked upon, and which controller will be assigned to which webpage the scope will be in. 

## **Fonts Folder:**
* This folder holds all the fonts needed for us to use on our webpages, along with any symbols we will like to use, like the 'caret' symbol (^) when sorting a column. It also includes files that we will potentially use as fonts, but may not end up using them.

## **CSS Folder:**
* This folder holds all the stylesheets needed to make our webpages prettified. More specifically, it includes all the minute details to give style to the webpages to look as 'pretty' as it may seem. 