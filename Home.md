# Welcome to the Gold Fish wiki!
**Gold Fish is a MERN stack application**  
_The documentation will describe the main project configurations, code style rules, rules for working with branches_

## Project structure:
The root folder should contain 3 folders frontend, backend and .git

**In the backend folder there should be:**
* "models" folder, contains models for database, file names should look like this `nameModel.js`
* "routes" folder, contains main routes, file names should look like this `nameRoutes.js`
* "utils" folder, contains middleware functions (check [Rules for naming functions](function-naming) )

## Rules for naming functions {#function-naming}
_Use verbs:_  
Name functions using verbs to describe the action they perform. For example, `getUser, createOrder, updateProduct`.  
_Use nouns:_  
Use nouns for functions that return objects or data, `getUserInfo, getProductList`.  
_Use camel case:_  
According to the standard, JavaScript uses camel case notation, where the first word begins with a lowercase letter and each subsequent word begins with a capital letter. For example, `getUserById, createNewOrder`.