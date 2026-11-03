The recipe management system can do 4 different things
1) Create a new recipe
2) delete a recently
3) Create a new step inside of a recipe
4) delete a step in a recipe

the contents inside of the files will not get edited, it only creates, deletes, or renames files and nothing else

## How to use it
1) open the folder RecipeManagement inside of the github repository and run the `Python3 RecepyManiger.py`; no virtual environment is needed
2) in the first prompt input "CREATE or C", "DELETE or D", "ADDSTEP or AS", "DELETESTEP or DS". 
each one enters one of the 4 different modes that can be done

### CREATE or C mode (create a new recipe)
1) will require a string for the name of the recipe and an integer for how many steps it should pregenerate
2) afterward it will tell you what ID it used (a number starting from 0), under the Recipes folder, you will find a folder with that ID, that is the recipe you just generated

### DELETE or D mode (delete a recipe)
1) will require to put in the ID of the recipe you want to delete
2) will delete that recipe and **ALL** contents inside of that folder, then any recipe behind that point will subtract one in ID value

### ADDSTEP or AS (create a new step)
1) will require to put in the ID of the recipe you want to add a step for and also either a step number or the '++' symbol which has special functionality
2 (a)) putting in just a number will just insert a blank step at that location, before it creates the new recipe file it will rename each step file behind that point to one step above it, then will create a blank step file and insert it there
2 (b)) adding the '++' will just append a new step to the end of the folder

### DELETESTEP or DS (delete a step)
1) will require to put in the ID of the recipe you want to modify and also the step you want to delete
2) will go to that recipe and delete that step then rename all files names one step less

## Default JSON arguments
when creating a new step and a new recipe, some default .json text gets added. to modify what it will show by default when creating a recipe, one can go open the `RecipeJSONFileDefaults` to change it