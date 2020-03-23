# Foundry : public Menu

 WeaponBlueprint[] blueprints
 PlayerInventory inventory

## Foundry()
queue up foundry open/close with UI events

## SetInventory(PlayerInventory inv)
set inventory to inv

# WeaponBlueprint : public UserWidget

 * Weapon weapon
 * Coin coinCost
 * Minerals mineralCost
 * Plastics plasticCost

## UnlockWeapon()
if inventory has enough of each resource unlock the weapon

# MachinePistolBlueprint : public WeaponBlueprint

## MachinePistolBlueprint()
set resource costs of weapon and set weapon to a MachinePistol

# AdvancedRifleBlueprint : public WeaponBlueprint

## AdvancedRifleBlueprint()
set resource costs of weapon and set weapon to an AdvancedRifle