# User Guide for Recipe App

This guide will simply tell you details on how to run my recipe app.

## Overview
The Recipe App allows you to manage recipes easily. You can:
Add new recipes to the app
Edit existing recipes
View details about your recipes
Delete recipes no longer needed
The app is built with React for the frontend, Node.js/Express for the backend, and MongoDB for storing recipe data.

## Running the App
To get started you can simply follow these steps:
Access the App: Open the app in your browser by going to http://localhost:3000 
Ensure Backend is Running: The backend should be running on http://localhost:4000. But make sure the backend server is up before using the frontend otherwise it will not run.
![image](https://github.com/user-attachments/assets/fe7b2209-84f2-45db-a2a4-ae1d53ca31d5)


## Creating a Recipe
To add a new recipe, simply follow these steps.
1. Open up your localhost and the app should load up like the following:
![image](https://github.com/user-attachments/assets/03a2cfff-7336-459d-a23f-57a0133e3331)

2. Once loaded up, simply fill in the recipe information as seen above, otherwise the recipe will not be created.
however, the image url is optional and if no image provided a sample image will display as following:
![image](https://github.com/user-attachments/assets/fa5e5d2a-004f-4f44-a1e1-fefdd418cc97)

3.Press the "Add Recipe" button and voila, your recipe will be displayed below and added to the MongoDB database.

## Editing, Deleting and Viewing Recipes

All of these steps are done once a recipe is added, as stated above.
All you must do is simply scroll down before the form and you will see your recipe displayed there.
![image](https://github.com/user-attachments/assets/16ca6bc0-9c75-4f12-b63d-f927c8aa0b38)

To edit a recipe, simply press that blue "Edit" button in the bottom left of the displayed recipe.
Hence, to delete a recipe, simply press the opposite "Delete" button on the right to it.
Once edited a recipe, input your desired changes and click "Save" to update the recipe in the database.
![image](https://github.com/user-attachments/assets/7d9e9c4c-eb67-44ae-bb39-fc59baa6f9a3)

Following these steps, the app should be running smoothly with all the recipes you desire. 
If you encounter any issues, make sure your backend is running and that you are entering the required data in the correct format.
Thank you for using the Recipe App!😊

