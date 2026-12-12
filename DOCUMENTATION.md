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
## setting things up
i dont know how to enplane the code without giving the code example so hear is me coding one live and how it works

```
import Tools.VoiceModule.VoiceDetectionRunner as VDR
    VDR.RenderMicrophone()
```
this will show the ui for accessing and changing the microphone settings, probably someone needs to change it to there ui

to start pasive/stop recording there is, this is the feture where saying "hay cookbook" will start active recording, this shuld be linked to a buttun action on the streamlit UI
```
    VDR.PassiveVoiceDetect_Start()
    VDR.PassiveVoiceDetect_End()
```

active recording happens after anyone says "hay cookbook", or uses the function
```
    ActiveVoiceDetect_Start()
```
active recording will stop (in both cases) after 10 seconds or 1 second of silents

## LLM infomration
this is only needed if you are planning to use an LLM, the LLM would like an immage, else there is no information the LLM gets, to add it add it to
```
    VDR.SetCurrentImage("test.png")
```
where the input is a string to the immage path

setting up the recepy shuld also be a need, where the first input is the current recepyID, and the 2nd input is the current step the person is on
```
    VDR.setRecepeyAndStep(1, 1)
```
there are also reset functions for thows values, helpfull when transfering UI's

```
    VDR.clearCurrentImage()
    VDR.clearRecepeyAndStep()
```

## before expection and output
note, we need to also tell the LLM what type of output and what it should do with that output, there is the VDR.SetInterests() function which takes a list of the things you are into like the example below

```
    VDR.SetInterests(["Needing help with the recepy", "List of allergens", "Go back a step"])
```
there we go, we told what were intrested into, but we forgot to tell what the code shuld do with thows intrestes, so you will have to go to Tools>VoiceModule>QuickSearch.py>def infoExtraction(type, sentence: str):, and add some code behind all teh case statments, there are 3 diffrent types that you can do

1) if you need to ask the LLM, just return "Ask LLM"
2) if you need some string processing form the sentence, like getting backa list of allergens, there would be the location to do that, and return that result
3) if the person askes to go back a step for refrence, simpley return none, (i.e., you dont need to do any string processing)
at the end, the code shuld look something like this:
```
def infoExtraction(type, sentence: str):

    CleanSentence = re.sub(r"[^\w\s]", "", sentence.lower())

    match type:
        case None:
            return None

        case "Needing help with the recepy":
            return "Ask LLM"

        case "List of allergens":
            FoundItems = set()
            allergens = getAllItems.getAllAllergen(
                convertRecipesIntoClass.get_recipes()
            )

            for item in allergens:
                item = item.lower().strip()

                # Match complete words, including multi-word allergens.
                pattern = rf"(?<!\w){re.escape(item)}(?!\w)"

                logging.debug(
                    f"Comparing allergen '{item}' " f"with sentence '{CleanSentence}'"
                )

                if re.search(pattern, CleanSentence):
                    FoundItems.add(item)

            logging.info(f"Found allergens: {FoundItems}")
            return FoundItems

        case "Go back a step":
            return None

        case _:
            logging.warning(f"Unknown extraction type: {type}")
            return None
```

now that the code know what it shuld do in each case, now we can get all the outputs from the code, as processing takes a long time, it can be that the output is not there immideyetly hence why its implemented like this below

## outputs
hear is some code for the outputs
you can ask VDR.GetNextOutputQueElement() if there is an output, if there is none, it will retrun none, if you do get an output, you get two things
1) what type it is for VDR.SetInterests() (so in my example either "Needing help with the recepy", "List of allergens" or "Go back a step")
2) the output from that you made in Tools>VoiceModule>QuickSearch.py>def infoExtraction(type, sentence: str):
so an exaple of setting this up would be

```
    while True:
        result = VDR.GetNextOutputQueElement()
        time.sleep(5) # this is needed else your ui dosent have time to update stuff in the background (dose not have to be 5secondes, 1second suffices)
        if result is not None:
            intent, responce = result

            if intent == "Needing help with the recepy":
                textToSpeech.TextToSpeech(responce)
                textToSpeech.PlayAudio()
            elif intent == "List of allergens":
                logging.info(
                    f"hear is the list of allergens the person has: {result}")
            elif intent == "Go back a step":
                # i dont know some function in the UI that goes back a single step
```

## compleated code
hear is a simple compleated code of everything

in main.py (or whereever you ui is)

```
    VDR.RenderMicrophone()
    VDR.PassiveVoiceDetect_Start()
    VDR.SetCurrentImage("test.png")
    VDR.setRecepeyAndStep(1, 1)

    VDR.SetInterests(["Needing help with the recepy",
                     "List of allergens", "Go back a step"])

    while True:
        result = VDR.GetNextOutputQueElement()
        time.sleep(5) # this is needed else your ui dosent have time to update stuff in the background (dose not have to be 5secondes, 1second suffices)
        if result is not None:
            intent, responce = result

            if intent == "Needing help with the recepy":
                textToSpeech.TextToSpeech(responce)
                textToSpeech.PlayAudio()
            elif intent == "List of allergens":
                logging.info(
                    f"hear is the list of allergens the person has: {result}")
            elif intent == "Go back a step":
                # i dont know some function in the UI that goes back a single step
```

in Tools>VoiceModule>QuickSearch.py>def infoExtraction(type, sentence: str):
```
def infoExtraction(type, sentence: str):

    CleanSentence = re.sub(r"[^\w\s]", "", sentence.lower())

    match type:
        case None:
            return None

        case "Needing help with the recepy":
            return "Ask LLM"

        case "List of allergens":
            FoundItems = set()
            allergens = getAllItems.getAllAllergen(
                convertRecipesIntoClass.get_recipes()
            )

            for item in allergens:
                item = item.lower().strip()

                # Match complete words, including multi-word allergens.
                pattern = rf"(?<!\w){re.escape(item)}(?!\w)"

                logging.debug(
                    f"Comparing allergen '{item}' " f"with sentence '{CleanSentence}'"
                )

                if re.search(pattern, CleanSentence):
                    FoundItems.add(item)

            logging.info(f"Found allergens: {FoundItems}")
            return FoundItems

        case "Go back a step":
            return None

        case _:
            logging.warning(f"Unknown extraction type: {type}")
            return None
```

and with that, you have a fully funtining system on haveing everything working with one another