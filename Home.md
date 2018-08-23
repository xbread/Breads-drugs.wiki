# Usage for DarkRP 

First, download DarkRP Modification: https://github.com/FPtje/darkrpmodification/tree/master/lua
then, add this into your entities.lua. 

`
DarkRP.createEntity("Speed Drug", {
    ent = "speed_drug",
    model = "models/props_junk/PopCan01a.mdl",
    price = 6500,
    max = 3,
    cmd = "speeddrug",
    allowed = {TEAM_GANG, TEAM_MOB} // who can use this?
})`