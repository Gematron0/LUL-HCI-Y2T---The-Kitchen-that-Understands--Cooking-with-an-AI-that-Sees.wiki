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
# User settings page
this is the page where the person picks the microphone, speaker and camera, sets the volumes and turns the voice commands on or off (made after the discord voice and video settings). the code is in `UI/UserSettings.py`

## setting things up
```
    import UI.UserSettings as UserSettings
    UserSettings.page(Current=1, Total=3, OnBack=None, OnNext=None, OnSkip=None)
```
this draws the page. Current and Total are only for the dots at the bottom (page 1 of 3), OnBack, OnNext and OnSkip are functions that run when the button is pressed, before the page is drawn again. if you dont give OnNext, the Next button just does `st.session_state.step += 1`, Skip does the same as OnNext when it has no function of its own, and Back is grey when there is no OnBack

the 3 buttons have the keys `settings-back`, `settings-skip` and `settings-next`, so they dont clash with the `next-button` and `back-button` of the cookbook

## reading what the person picked
you dont need the page to be open for this, if the person never opened it you just get the defaults. everything is saved per browser tab, so 2 people on 2 tabs dont mix
```
    UserSettings.get_settings()
    UserSettings.voice_commands_on()
    UserSettings.assistant_volume()
    UserSettings.get_status()
```
1) `get_settings()` gives a dict with `mic_id`, `speaker_id`, `camera_id` (the id of the device in the browser, "default" is the device of the system), `mic_label`, `speaker_label`, `camera_label`, `mic_volume`, `speaker_volume`, `assistant_volume` (0 to 100) and `voice_commands` (True or False)
2) `voice_commands_on()` is True when "Enable voice commands" is on. it is ON by default, the person can switch it off
3) `assistant_volume()` is a number from 0 to 1, speaker volume times assistant volume
4) `get_status()` gives the permission of the microphone ("prompt", "granted", "denied", "unsupported" or "insecure"), the result of the microphone test and the devices the browser found
5) `mic_constraint()` and `camera_constraint()` give what you put in `media_stream_constraints` of streamlit_webrtc (`True` = default device, else the device the person picked)

## linking it to the voice detection
the voice commands are ON by default, can be switched off, so before you start the microphone in your UI ask the switch first
```
    if UserSettings.voice_commands_on():
        VDR.SetInterests(["Needing help with the recepy", "List of allergens", "Go back a step"])
        VDR.RenderMicrophone()
        VDR.PassiveVoiceDetect_Start()
    else:
        VDR.PassiveVoiceDetect_End()
```
this is what `voice_panel()` in `UI/StartupLoadingUI3.py` does

## volume of the spoken sentences
if your screen speaks, add one line between making the sound and playing it
```
    textToSpeech.TextToSpeech(text, "speech.wav")
    UserSettings.apply_volume("speech.wav")
    textToSpeech.PlayAudio("speech.wav")
```
it changes the file to the volume the person set (speaker volume times assistant volume), with the default settings that is 60%. only 16 bit wav files work (that is what piper makes), any other file is left alone and a problem with the file is only logged, so it will never crash your UI. the warning system already does this, the other screens can add it when they want

# Warning system
shows warnings while the person is cooking (boiling water, raw food, hot pan or oil, allergens, a timer that is done, knife) and says the worst one out loud. the code is in `UI/WarningPanel.py` and the logic behind it is in `Tools/warningSystem.py`. 

## setting things up
the cooking screen (`cookbook_page()` in `UI/StartupLoadingUI3.py`) already calls the warning panel itself, so you dont have to add anything in main.py. if main.py calls `WarningPanel.Run` too, every warning is shown 2 times
if you make another screen that needs the warnings, call this once on it
```
    WarningPanel.Run(st.container())   # call this AFTER the screen was drawn
```
`Run` does nothing as long as no recipe is open

## what it reads
it reads these from `st.session_state` (the cooking screen already sets them)
1) `AllRecipes` and `RecipeKeys`, the recipes and the name to id dict
2) `recipe`, the name of the recipe that is open
3) `recipe_step`, the step the person is on (0 is the first step)
4) `avoid`, the list of allergens the person has

so you dont have to tell the warning system anything. if a voice command (or anything else) changes `recipe`, `recipe_step` or `avoid`, the warnings follow by themselves

## what it gives back
`st.session_state.KitchenShown` is the list of warnings that are on the screen right now, newest first. every warning has
1) `Code` (like "boiling_water") and `Title`, `Message` for the text on the screen
2) `Severity`, one of INFO, WARNING or CRITICAL
3) `Source`, one of "image" (the camera), "timer", "step" or "recipe"
4) `ShouldSpeak` and `SpokenMessage`, only the worst warning is spoken and only from WARNING and up

the engine itself is `st.session_state.KitchenWarner` (`SetUserAllergens`, `StartRecipe`, `StartStep`, `Update`), you normally dont need it

# Showing found recipes
shows the recipes that the search found as cards, with the allergens and a button "Open this recipe". the code is in `UI/RecipeResults.py`
```
    import UI.RecipeResults as RecipeResults
    opened = RecipeResults.DisplayRecipes(RecipeIDs, st.session_state.AllRecipes, AvoidAllergens=st.session_state.get("avoid", []))
```

Parameters:
RecipeIDs (list): recipe IDs with i[0] the most likely match (what the search gives back)
RecipesClass (list): every Recipes object (the AllRecipes of the app)
AvoidAllergens (list): recipes with one of these allergens are hidden, the person sees a line that says which ones were hidden
MaxResults (int): how many recipes are shown at first, "Show more" adds this many again
Ranked (bool): False when nothing was searched (then nobody gets the "Best match" label)
Key (str): only needed if you use the function twice on the same page
ShowOpenButton (bool): False means only show the recipes, without the button
OnOpen (function): called as OnOpen(recipe_id) when a button is pressed, BEFORE the page runs again. use it to change widgets (like the recipe selectbox), that is not possible later in the same run

Returns:
int or None: the ID of the recipe whose "Open this recipe" button was pressed in this run, else None

it uses expanders, so it can not be called inside of another `st.expander`. if you only need the filtering and no drawing there is `RecipeResults.PickRecipes(RecipeIDs, RecipesClass, AvoidAllergens)`, it gives back (recipes to show, recipes hidden because of an allergy, IDs that dont exist)

# Timers
more than one timer at the same time, the code is in `Tools/timers.py`. every browser tab has its own timers
```
    import Tools.timers as timers
    pasta = timers.create_timer(10, "minutes", "Pasta")
    timers.add_time(pasta, 2, "minutes")
    timers.time_left(pasta)
    timers.cancel_timer(pasta)
```
1) `create_timer(Amount, Unit="seconds", Name=None, TimerId=None)` makes a timer and gives back its id. Unit is "seconds", "minutes" or "hours" (also s, min and h work)
2) `add_time(TimerId, Amount, Unit)` makes a timer longer
3) `cancel_timer(TimerId)` stops it, gives back True if it existed
4) `time_left(TimerId)` is the seconds that are left (0 if it is done or does not exist)
5) `get_timer(TimerId)` and `list_timers()` give `{"id", "name", "left"}`, the timer that runs out first is on top
6) `check_timers()` gives back a list like "Pasta is done!" for every timer that just ran out, and removes those timers. call it once in a while (the cooking screen does it every second)

the cooking screen names its timers "Step 1", "Step 2" and so on, and the warning system stays quiet about a step that already has a timer

the cooking screen also has a button "Start 10 min timer for this step". the time is read from the text of the step: `warningSystem.StepTimerDuration(StepText, NextStepText=None)` gives back `(min, max)` seconds, or None if the step has no time. for a range like "1 to 2 hours" the shorter time is used. one click makes the timer "Step N", a second click on the same step does not make another one

and with that, you have a fully funtining system on haveing everything working with one another