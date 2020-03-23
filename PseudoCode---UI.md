# UIButton -> UButton

## _virtual void_ Activate

# ArsenalButton -> UIButton

## _override void_ Activate
Execute UIManager's ArsenalOpen function.

# ContinueButton -> UIButton

## _override void_ Activate
Execute UIManager's CloseExtract function.

Execute GameEventManager's TriggerUnPause function.

# MainMenuButton -> UIButton

## _override void_ Activate
UE's version of LoadScene "MainMenu".

# MissionButton -> UIButton

**Mission** targetLevel

## _void_ Start
If the targetLevel is not unlocked,

   Execute gameObject's SetActive function with parameter: false.

## _override void_ Activate
Execute MissionTracker's SetCurrentMission function with parameter: targetLevel.

If targetLevel is unlocked,

   UE's version of LoadScene "targetLevel's function GetName".

# NavigationButton -> UIButton

## _override void_ Activate
Execute UIManager's OpenNav function.

# RetryButton -> UIButton

## _override void_ Activate
UE's version of LoadScene "targetLevel's function GetName".

# WeaponButton -> UIButton

**GameObject** weapon

## _override void_ Activate
Set the player's equipped weapon to weapon (Post Port: check to see if weapon is unlocked first).

# Menu -> UUserWidget

## _void_ Update
If the input button "Cancel" is triggered,
   Execute the Back function.

## _virtual void_ Back

# Arsenal -> Menu

## _void_ Awake
Execute the gameObject's SetActive function with parameter: false.

Add OpenArsenal function to the UIManager's OpenArsenal event.

Add CloseArsenal function to the UIManager's CloseArsenal event.

## _override void_ Back
Execute UIManager's ArsenalClose function.

## _void_ OpenArsenal
Execute gameObject's SetActive function with parameter: true.

## _void_ CloseArsenal
Execute gameObject's SetActive function with parameter: false.

# Extraction -> Menu

## _void_ Awake

Execute gameObject's SetActive function with parameter: false.

Add OpenExtraction function to the UIManager's OpenExtraction event.

Add CloseExtraction function to the UIManager's CloseExtraction event.

## _void_ OpenExtraction
Execute gameObject's SetActive function with parameter: true.

## _void_ CloseExtraction
Execute gameObject's SetActive function with parameter: false.

# MainMenu -> Menu

## _void_ Awake

Add OpenNavigation function to the UIManager's OpenNavigation event.

Add CloseNavigation function to the UIManager's CloseNavigation event.

Add OpenArsenal function to the UIManager's OpenArsenal event.

Add CloseArsenal function to the UIManager's CloseArsenal event.

## _override void_ Back
Execute Application's Quit function.

## _void_ OpenNavigation
Execute gameObject's SetActive function with parameter: false.

## _void_ CloseNavigation
Execute gameObject's SetActive function with parameter: true.

## _void_ OpenArsenal
Execute gameObject's SetActive function with parameter: false.

## _void_ CloseArsenal
Execute gameObject's SetActive function with parameter: true.

# MissionCompleteMenu -> Menu

## _void_ Awake
Execute MissionTracker's CurrentMission's Complete function.

Execute MissionData's Save function.

# Navigation -> Menu

**Transform** missionButtonContainer

## _void_ Awake

Execute gameObject's SetActive function with parameter: false.

Add OpenNavigation function to the UIManager's OpenNavigation event.

Add CloseNavigation function to the UIManager's CloseNavigation event.

Set missionButtonContainer to this object's first child component.

Execute the SetMissionButtons function.

## _override back_ Back
Execute the UIManager's CloseNav function.

## _void_ OpenNavigation
Execute gameObject's SetActive function with parameter: true.

## _void_ CloseNavigation
Execute gameObject's SetActive function with parameter: false.

## _void_ SetMissionButtons
For each ButtonTransform in missionButtonContainer,

   Set local **Text** Button to the text component of the ButtonTransform's Child[0].

   Loop through the MissionData's Missions

     If local **Text** equals the name of Mission
         
        Set ButtonTransform's targetLevel to MissionData's Mission[i].

        Break the loop.
