<img width="394" height="357" alt="image" src="https://github.com/user-attachments/assets/60ecc275-0d30-4385-a0d1-52b3c0748ebb" />


Search nodes enable "searching" for items.

The contents of the search are randomized per object and use the following script:

``` LUA

local part = script.Parent
local ProximityPrompt = part:FindFirstChildOfClass("ProximityPrompt")
if not ProximityPrompt then
    ProximityPrompt = Instance.new("ProximityPrompt")
    ProximityPrompt.ActionText = "Search"
    ProximityPrompt.ObjectText = "Search Node"
    ProximityPrompt.HoldDuration = 2
    ProximityPrompt.RequiresLineOfSight = false
    ProximityPrompt.MaxActivationDistance = 10
    ProximityPrompt.Parent = part
end

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local SearchNotification = ReplicatedStorage:FindFirstChild("SearchNotification")
local COOLDOWN = 10 -- seconds

-- Loot table: {Name = "ItemName", Chance = 0.3} (chance is 0-1, total does not need to sum to 1)
-- Add or remove items and adjust chances as needed
local lootTable = {
    {Name = "Peaches", Chance = 0.25},
    {Name = "Unkown Foodcan", Chance = 0.15},
    {Name = "Nothing", Chance = 0.6}, -- "Nothing" is a special entry for finding nothing
}

local lastSearch = {}

-- Weighted random selection function
local function getRandomLoot()
    local totalWeight = 0
    for i, entry in lootTable do
        totalWeight = totalWeight + entry.Chance
    end
    local rand = math.random()
    local accum = 0
    for i, entry in lootTable do
        accum = accum + entry.Chance
        if rand <= accum / totalWeight then
            return entry.Name
        end
    end
    -- Fallback in case of rounding errors
    return "Nothing"
end

ProximityPrompt.Triggered:Connect(function(player)
    if lastSearch[player.UserId] and tick() - lastSearch[player.UserId] < COOLDOWN then
        -- Still on cooldown, ignore
        return
    end
    lastSearch[player.UserId] = tick()
    -- Search logic
    local lootResult = getRandomLoot()
    local foundItem = nil
    if lootResult ~= "Nothing" then
        local item = game.Workspace:FindFirstChild(lootResult)
        if item and item:IsA("Tool") then
            local backpack = player:FindFirstChild("Backpack")
            if backpack then
                item:Clone().Parent = backpack
                foundItem = lootResult
            end
        end
    end
    -- Notify player
    if SearchNotification then
        if foundItem then
            SearchNotification:FireClient(player, "You found: "..foundItem.."!")
        else
            SearchNotification:FireClient(player, "You found nothing.")
        end
    end
end)



```

<img width="715" height="592" alt="image" src="https://github.com/user-attachments/assets/28370dbc-0548-41ce-a465-58b9b91855a6" />


Searching will trigger and animation, a sound and a particle system.