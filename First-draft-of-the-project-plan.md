# First draft on what the app should do
The idea of this project would be split into an app that can be used on a phone/computer/other devices, as it would work as a recipe book with a couple of different functionality

Once the app lodes, it will look at a specific folder which will contain multiple folders inside. Each folder would be a recipe. (so (app name) > spaghetti & (app name) > rice, ect…)
Side feature: able to install recipes, since each recipe would then be a zip file that would just need to be extracted at a specific folde

# Main app interface
On the app there will be two different search features
1. A normal alphabetical search feature 
2. a method to tag what ingredients you currently have like chips of different ingredients. The search results will be sorted on how many missing ingredients you would need instead of alphabetically. If the ingredient for the chips isn't displayed the search box in (1) can be used to narrow down the chips that do exist
  2a. There will also be the added feature of taking a photo with the phone/computer and the computer figuring out what ingredients you have, then using the chips above to select them

Below the search box there would be a list of recipes that can be done with the items and also name in an alphabetical order, once clicking on a recipe, that recipe opens 

# Displaying the recipe
Inside of that recipe folder there will be a .json file per step. Each step will have access to have a file path to a photo to be displayed as well as the center point of the image so that the image can scale currently to different devices, and also some text for the actual instruction, the use of “[]” inside of the text inside of the .json file can signify an ingredients and also an amount so people would not need to scroll to the beginning of the recipe and see the amount that they need. A percentage could also be added to say that only a certain amount of said ingredient is needed (e.g., [ground beef, 25%]). The program should automatically calculate the actual amount of grams needed and update if there are more or less servers are going to be produced 

There will be two different voice recognition systems running on the background; if the first one dose not understand, then the 2nd one will start up with more features
1. A simple one, this would be able to understand commands like next step, go back a step, set up a 10 minute timer, tell me the next step, stop the timer, ect… that will just go forward and back steps. Anything that the first voice system doesn't understand will go to the 2nd system
2. The complex one, this would also have access to the camera and also has all of the recipe files and also how far the user is in the recipe, this could output more guided responses.