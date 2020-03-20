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
Set the player's equipped weapon to weapon.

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






