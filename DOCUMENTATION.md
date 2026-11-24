# Recepy manigment system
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
when creating a new step and a new recipe, some default .json text gets added. to modify what it will show by default when creating a recipe, one can go open the `RecipeJSONFileDefaults` to change it\

# Search algerithem
Searches thru a database to get recipes that follow citrin patters

Parameters:
SearchQuery (dict): a dict where
    key: the type of search (getPossibleSearchTypes())
    value: an array of all search queuers that should be preformed with that search
RecipesClass (list): A OOP list of every recipe stored inside of the DB

Returns:
list: a list of RecipesID (which are inside of the RecipesClass) with the i[0] being the most likely result and i[-1] being the least likely

there are 5 diffrent stages for this process
1) check if all elements are right (so the input is a dict and also a list)
2) look the keys in the SearchQuery and check if there all right, adding them to a list when possible
3) looping thrue the dictinary and askin a function the search type, and the query, that function returs a set of all recepies that follow that requerments, which gets all added to a list
4) new dict is created with every recepies ID, and set to 0, then the list of sets gets looped and each matching id will get +1 point
5) constently find the max value and add that key to the list, the remove that key form the dict, then returns that list

# voice detection and recognition
note: all of this workes off teh bases of your defalt microphone on your OS, make shure its set to something that works

passiveVoiceDetection.start()
startes the pasive voice detection
it waites untill a person says "hay cookbook" and then will run the activeVoiceDetection.start()

passiveVoiceDetection.stop()
stops the passiveVoiceDetection

activeVoiceDetection.start()
records a 7 second file (command.wav) or untill it hears 1.5 seconds of silence, then sends that file to _cookUnderstandProcess()

activeVoiceDetection.setVoiceCheckRequirements(["string", "another string", "ect..."])
sets in the requierments for setVoiceCheckRequirements. when the voice gets run thrue it will return one of the items form that list that best fits what the user wants
for example you set it to: setVoiceCheckRequirements(["gives a list of allergeys", "wants to go back to the previus step", "needs more help understanding the recepy"])
and the user says: "i have allergeys to both soy and wheat"
then the function will return "gives a list of allergeys"

note: if setVoiceCheckRequirements is one item, the code will jsut return that one item and the AI isnt run at all

activeVoiceDetection._cookUnderstandProcess()   (do not run this command in main.py, i.e., dont run it at all)
dose a step by step process
1) converts the command.wav file into text
2) takes that text and looks for what the user probobly want to do, like what command it would wnat to run
3) takes in the string and the return from the setVoiceCheckRequirements() and can process the string, so for example, if the person gives a "gives a list of allergeys"
then it could do this to the users input
```
case "List of allergens":
    FoundItems = set()
    for item in (x.lower() for x in getAllItems.getAllAllergen(convertRecipesIntoClass.get_recipes())):
        logging.debug(f"comparing {item} with {CleanSentence}")
        if f" {item} " in CleanSentence:
            FoundItems.add(item)

        return FoundItems
```
4) if FoundItems returns anything append it to LatestResult and LatestInput

activeVoiceDetection.areThereResults():
returns true of false dependent on if there are resunts that need to be processed

getNextResult():
returns the LatestResult and LatestInput
LatestResult is whatever processed text that came out of 3
LatestInput is whatever was that input to get that processed output like "gives a list of allergeys"

example code on how it could look like:
```
UserAllergens = set()
activeVoiceDetection.setVoiceCheckRequirements(["List of allergens", "Go back a step"])
passiveVoiceDetection.start()

while True:
    time.sleep(1)
    if activeVoiceDetection.areThereResults() == False:
        continue

    searchType, results = activeVoiceDetection.getNextResult()
    match searchType
        case "List of allergens":
            print(results)
            UserAllergens.add(results)
        case "Go back a step":
            UI.gobackastep()
```


note: if you add a new type in setVoiceCheckRequirements, make shure you go to quickSearch.py under infoExtraction and either add info extraction or atleast
```
case "custom step name":
    return ""

example:
case "Go back a step":
    return ""
```
returning None will make it not go back to the getNextResult() function as it assumes that it was a bug