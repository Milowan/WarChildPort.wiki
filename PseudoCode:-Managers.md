# AIManager

**Array of Enemies**: AIPool
**Int**: Poolsize
**GameObject**: BasicRiflemanPrefab
**GameObject**: AdvancedRiflemanPrefab
**GameObject**: MachinePistolerPrefab
**Array of Transforms**: spawnPoints
**Character**: initialTarget

## _void_ Awake,
Set the pool size to 30
Loop through the pool,
   make 1/3 of the pool riflemen
   make 1/3 of the pool advanced riflemen
   make the last third of the pool machine pistol men
Set spawnPoints size to the number of children of this manager
Loop through the pool,
   set spawnPoint[i] to child[i] position

## _void_ StartWithTarget(**Character**),
Set initialTarget to function parameter

## _Transform[]_ GetSpawnPoints
Return spawnPoints

## _Enemy_ GetInactiveEnemy
Create temp variable type **Enemy**
For each Enemy in AIPool
   if this enemy is active
      set the temp variable to this enemy
      set the temp variable's target to initialTarget
      break the loop
Return the temp variable

## _int_ GetPoolSize
Return AIPool length/size/count

# BulletManager

## _void_ Start
## _void_ Update

