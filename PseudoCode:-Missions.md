# MissionData

**static List<Mission>** missions

## _static void_ AddToList(**Mission**)
If missions is null,

   Set missions to new List<Mission>.

Execute mission's Add function with parameter: AddToList's function parameter.

## _static void_ Save
If missions is null,

   Set missions to new List<Mission>.

Set local **Filestream** to new saveFile.

Set local **BinaryFormatter** to new BinaryFormatter.

Execute the formatter's Serialize function with the parameters: stream, missions.

Execute the stream's Close function.

## _static void_ Load
If missions is null,

   Set missions to new List<Mission>.

If a saveFile exists,

   Set local **Filestream** to existing saveFile.

   Set local **BinaryFormatter** to new BinaryFormatter.

   Set missions to formatter's Deserialize with parameter: stream, cast as List<Mission>.

# Initializer -> AActor

## _void_ Start
Execute the MissionData's Load function.

If missions count is 0,

   Execute GenerateMissions function.

Unreal version of loading the Unreal version of the "scene": MainMenu.

## _void_ GenerateMissions
Execute MissionData's AddToList with parameters:

   new Mission: Defense, true.

Execute MissionData's AddToList with parameters:

   new Mission: Exterminate, false, missions[0].