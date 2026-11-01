# App Functionality & Folder Structure: Draft
The project would run on a computer/desktop device with access to a camera. The app can use the camera to analyse the ingredients the user has, display possible recipes based on the available ingredients and quantities, and provide real-time assistance while preparing and cooking the meal.

The folder structure is feature-based, organising folders by app name, recipe type, and step-by-step instructions within each recipe. The folders ensure each feature (recipe) lives in its own folder, enabling high cohesion because every element, instruction, and codebase lives in a location based on its feature. This structure supports easier teamwork and scalability while working simultaneously; each group member can focus on different implementations without disrupting other features or Git conflicts. This also allows future development of side features, such as installing additional recipes; each recipe would be a zip file extracted into a specific folder.

Example folder structure

<img width="259" height="392" alt="folder-structure" src="https://github.com/user-attachments/assets/cece7bd2-58eb-4c8e-96a7-d0726e3e77e2" />

# Main App Interface
**Search Features**
**Searching for a Recipe**
1. User inputs a Dish Name
2. User inputs the ingredients they contain
3. Cooking Assistant performs a search based on Dish Name and ingredient names and quantities, to select a suitable Dish
4. User may choose which Recipe they would like to follow

**Searching from Available Ingredients**
1. User inputs/displays current ingredients for the Cooking Assistant to analyse
2. Cooking Assistant performs a search based on: Ingredient type and Quantity of Ingredient
3. Cooking Assistant performs a search based on: Which Recipe contains most or all the ingredients and quantities required to complete the dish
4. Cooking Assistant performs a search based on: What type of kitchen utensils the user contains, or if alternatives are possible
5. User may choose the displayed Recipes based of the ingredients they have available

Below the search box there would be a list of recipes that can be done with the items and also name in an alphabetical order, once clicking on a recipe, that recipe opens 

# Displaying the recipe
Inside of that recipe folder there will be a .json file per step. Each step will have access to have a file path to a photo to be displayed as well as the center point of the image so that the image can scale currently to different devices, and also some text for the actual instruction, the use of “[]” inside of the text inside of the .json file can signify an ingredients and also an amount so people would not need to scroll to the beginning of the recipe and see the amount that they need. A percentage could also be added to say that only a certain amount of said ingredient is needed (e.g., [ground beef, 25%]). The program should automatically calculate the actual amount of grams needed and update if there are more or less servers are going to be produced 

There will be two different voice recognition systems running on the background; if the first one dose not understand, then the 2nd one will start up with more features
1. A simple one, this would be able to understand commands like next step, go back a step, set up a 10 minute timer, tell me the next step, stop the timer, ect… that will just go forward and back steps. Anything that the first voice system doesn't understand will go to the 2nd system
2. The complex one, this would also have access to the camera and also has all of the recipe files and also how far the user is in the recipe, this could output more guided responses.