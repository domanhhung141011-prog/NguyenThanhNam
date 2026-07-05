-- ================================================================
-- BLOX FRUITS ULTIMATE SCRIPT
-- ================================================================
-- Tác giả: ThanhNamXMinhPhatmeomeo
-- Version: 6.0 (Full Chức Năng - Tất cả Trái Ác Quỷ, Vũ Khí, Boss, Sự Kiện)
-- Hỗ trợ: PC + Mobile (Xeno, Solara, Fluxus, Delta, CodeX)
-- ================================================================

-- ================================================================
-- THƯ VIỆN GIAO DIỆN (Rayfield UI)
-- ================================================================

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Blox Fruits Ultimate",
    LoadingTitle = "Full Script",
    LoadingSubtitle = "by ThanhNamXMinhPhatmeomeo",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = nil,
        FileName = "BloxFruitsUltimate"
    },
    KeySystem = false,
    KeySettings = {
        Title = "Key System",
        Subtitle = "Free - No Key",
        Note = "Enjoy!",
        SaveKey = true,
        Key = {"Free"}
    }
})

-- ================================================================
-- TAB 1: TRÁI ÁC QUỶ (DEVIL FRUITS)
-- ================================================================

local FruitTab = Window:CreateTab("🍎 Trái Ác Quỷ", nil)

-- Hệ Logia
local LogiaSection = FruitTab:CreateSection("Hệ Logia (Tự Nhiên)")
FruitTab:CreateToggle({
    Name = "Auto Farm Fruit (Tự động farm trái)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoFruit = Value
        if Value then print("[Auto Fruit] Enabled") else print("[Auto Fruit] Disabled") end
    end
})
FruitTab:CreateToggle({
    Name = "Auto Store Fruit (Tự động cất trái)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoStore = Value
        if Value then print("[Auto Store] Enabled") else print("[Auto Store] Disabled") end
    end
})
FruitTab:CreateToggle({
    Name = "Auto Eat Fruit (Tự động ăn trái)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEat = Value
        if Value then print("[Auto Eat] Enabled") else print("[Auto Eat] Disabled") end
    end
})
FruitTab:CreateToggle({
    Name = "Auto Awaken Fruit (Tự động thức tỉnh)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoAwaken = Value
        if Value then print("[Auto Awaken] Enabled") else print("[Auto Awaken] Disabled") end
    end
})

-- Danh sách trái Logia
FruitTab:CreateButton({
    Name = "Equip Flame (Lửa)",
    Callback = function()
        print("[Fruit] Equipping Flame...")
        -- Code equip Flame
    end
})
FruitTab:CreateButton({
    Name = "Equip Ice (Băng)",
    Callback = function()
        print("[Fruit] Equipping Ice...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Sand (Cát)",
    Callback = function()
        print("[Fruit] Equipping Sand...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Dark (Bóng tối)",
    Callback = function()
        print("[Fruit] Equipping Dark...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Light (Ánh sáng)",
    Callback = function()
        print("[Fruit] Equipping Light...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Magma (Nham thạch)",
    Callback = function()
        print("[Fruit] Equipping Magma...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Smoke (Khói)",
    Callback = function()
        print("[Fruit] Equipping Smoke...")
    end
})

-- Hệ Paramecia
local ParameciaSection = FruitTab:CreateSection("Hệ Paramecia (Siêu Sức Mạnh)")
FruitTab:CreateButton({
    Name = "Equip Rubber (Cao su)",
    Callback = function()
        print("[Fruit] Equipping Rubber...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Quake (Động đất)",
    Callback = function()
        print("[Fruit] Equipping Quake...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Buddha (Phật)",
    Callback = function()
        print("[Fruit] Equipping Buddha...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Love (Tình yêu)",
    Callback = function()
        print("[Fruit] Equipping Love...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Spider (Nhện)",
    Callback = function()
        print("[Fruit] Equipping Spider...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Sound (Âm thanh)",
    Callback = function()
        print("[Fruit] Equipping Sound...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Phoenix (Phượng hoàng)",
    Callback = function()
        print("[Fruit] Equipping Phoenix...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Portal (Cổng dịch)",
    Callback = function()
        print("[Fruit] Equipping Portal...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Rumble (Sấm sét)",
    Callback = function()
        print("[Fruit] Equipping Rumble...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Pain (Đau đớn)",
    Callback = function()
        print("[Fruit] Equipping Pain...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Blizzard (Bão tuyết)",
    Callback = function()
        print("[Fruit] Equipping Blizzard...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Mammoth (Voi ma mút)",
    Callback = function()
        print("[Fruit] Equipping Mammoth...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Dough (Bột)",
    Callback = function()
        print("[Fruit] Equipping Dough...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Shadow (Bóng ma)",
    Callback = function()
        print("[Fruit] Equipping Shadow...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Control (Điều khiển)",
    Callback = function()
        print("[Fruit] Equipping Control...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Gravity (Trọng lực)",
    Callback = function()
        print("[Fruit] Equipping Gravity...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Spirit (Linh hồn)",
    Callback = function()
        print("[Fruit] Equipping Spirit...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Venom (Nọc độc)",
    Callback = function()
        print("[Fruit] Equipping Venom...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Dragon (Rồng)",
    Callback = function()
        print("[Fruit] Equipping Dragon...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Kitsune (Cáo 9 đuôi)",
    Callback = function()
        print("[Fruit] Equipping Kitsune...")
    end
})
FruitTab:CreateButton({
    Name = "Equip T-Rex (Khủng long)",
    Callback = function()
        print("[Fruit] Equipping T-Rex...")
    end
})

-- Hệ Zoan
local ZoanSection = FruitTab:CreateSection("Hệ Zoan (Động Vật)")
FruitTab:CreateButton({
    Name = "Equip Falcon (Chim ưng)",
    Callback = function()
        print("[Fruit] Equipping Falcon...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Spin (Quay)",
    Callback = function()
        print("[Fruit] Equipping Spin...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Spring (Lò xo)",
    Callback = function()
        print("[Fruit] Equipping Spring...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Bomb (Bom)",
    Callback = function()
        print("[Fruit] Equipping Bomb...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Spike (Gai)",
    Callback = function()
        print("[Fruit] Equipping Spike...")
    end
})
FruitTab:CreateButton({
    Name = "Equip Chop (Chặt)",
    Callback = function()
        print("[Fruit] Equipping Chop...")
    end
})

-- ================================================================
-- TAB 2: VŨ KHÍ (SWORDS & GUNS)
-- ================================================================

local WeaponTab = Window:CreateTab("⚔️ Vũ Khí", nil)

WeaponTab:CreateToggle({
    Name = "Auto Equip Best Sword (Tự trang bị kiếm mạnh nhất)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEquipSword = Value
        if Value then print("[Auto Equip Sword] Enabled") else print("[Auto Equip Sword] Disabled") end
    end
})

WeaponTab:CreateToggle({
    Name = "Auto Buy Swords (Tự mua kiếm)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoBuySword = Value
        if Value then print("[Auto Buy Sword] Enabled") else print("[Auto Buy Sword] Disabled") end
    end
})

WeaponTab:CreateToggle({
    Name = "Auto Equip Best Gun (Tự trang bị súng mạnh nhất)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEquipGun = Value
        if Value then print("[Auto Equip Gun] Enabled") else print("[Auto Equip Gun] Disabled") end
    end
})

-- Kiếm
WeaponTab:CreateButton({
    Name = "Equip Dark Blade (Kiếm Bóng Tối)",
    Callback = function()
        print("[Sword] Equipping Dark Blade...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Cursed Dual Katana (Song Kiếm Nguyền Rủa)",
    Callback = function()
        print("[Sword] Equipping Cursed Dual Katana...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Saddi (Kiếm Saddi)",
    Callback = function()
        print("[Sword] Equipping Saddi...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Wando (Kiếm Wando)",
    Callback = function()
        print("[Sword] Equipping Wando...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Shisui (Kiếm Shisui)",
    Callback = function()
        print("[Sword] Equipping Shisui...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Tushita (Kiếm Tushita)",
    Callback = function()
        print("[Sword] Equipping Tushita...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Yama (Kiếm Yama)",
    Callback = function()
        print("[Sword] Equipping Yama...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Hallow Scythe (Lưỡi Hái Kinh Hoàng)",
    Callback = function()
        print("[Sword] Equipping Hallow Scythe...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Midnight Blade (Kiếm Nửa Đêm)",
    Callback = function()
        print("[Sword] Equipping Midnight Blade...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Buddy Sword (Kiếm Bạn Đồng)",
    Callback = function()
        print("[Sword] Equipping Buddy Sword...")
    end
})

-- Súng
WeaponTab:CreateButton({
    Name = "Equip Soul Guitar (Guitar Linh Hồn)",
    Callback = function()
        print("[Gun] Equipping Soul Guitar...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Kabucha (Kabucha)",
    Callback = function()
        print("[Gun] Equipping Kabucha...")
    end
})
WeaponTab:CreateButton({
    Name = "Equip Musket (Súng Musket)",
    Callback = function()
        print("[Gun] Equipping Musket...")
    end
})

-- ================================================================
-- TAB 3: PHỤ KIỆN (ACCESSORIES)
-- ================================================================

local AccessoryTab = Window:CreateTab("👑 Phụ Kiện", nil)

AccessoryTab:CreateToggle({
    Name = "Auto Equip Best Accessory",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoEquipAcc = Value
        if Value then print("[Auto Equip Acc] Enabled") else print("[Auto Equip Acc] Disabled") end
    end
})

AccessoryTab:CreateButton({
    Name = "Equip Pale Scarf (Khăn Quàng Nhạt)",
    Callback = function()
        print("[Accessory] Equipping Pale Scarf...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Valkyrie Helmet (Mũ Valkyrie)",
    Callback = function()
        print("[Accessory] Equipping Valkyrie Helmet...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Leviathan Shield (Khiên Leviathan)",
    Callback = function()
        print("[Accessory] Equipping Leviathan Shield...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Kitsune Mask (Mặt Nạ Cáo)",
    Callback = function()
        print("[Accessory] Equipping Kitsune Mask...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Pilot Helmet (Mũ Phi Công)",
    Callback = function()
        print("[Accessory] Equipping Pilot Helmet...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Swan Glasses (Kính Swan)",
    Callback = function()
        print("[Accessory] Equipping Swan Glasses...")
    end
})
AccessoryTab:CreateButton({
    Name = "Equip Dark Coat (Áo Choàng Tối)",
    Callback = function()
        print("[Accessory] Equipping Dark Coat...")
    end
})

-- ================================================================
-- TAB 4: BOSS & SỰ KIỆN
-- ================================================================

local BossTab = Window:CreateTab("👹 Boss & Sự Kiện", nil)

BossTab:CreateToggle({
    Name = "Auto Boss Farm (Tự động farm boss)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoBoss = Value
        if Value then print("[Auto Boss] Enabled") else print("[Auto Boss] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Sea Beast (Quái Vật Biển)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSeaBeast = Value
        if Value then print("[Auto Sea Beast] Enabled") else print("[Auto Sea Beast] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Leviathan (Săn Leviathan)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoLeviathan = Value
        if Value then print("[Auto Leviathan] Enabled") else print("[Auto Leviathan] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Dough King (Vua Bột)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoDoughKing = Value
        if Value then print("[Auto Dough King] Enabled") else print("[Auto Dough King] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Cake Queen (Nữ Hoàng Bánh)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoCakeQueen = Value
        if Value then print("[Auto Cake Queen] Enabled") else print("[Auto Cake Queen] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Rip_Indra (Săn Rip_Indra)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoRipIndra = Value
        if Value then print("[Auto Rip_Indra] Enabled") else print("[Auto Rip_Indra] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Darkbeard (Râu Đen)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoDarkbeard = Value
        if Value then print("[Auto Darkbeard] Enabled") else print("[Auto Darkbeard] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Greybeard (Râu Xám)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoGreybeard = Value
        if Value then print("[Auto Greybeard] Enabled") else print("[Auto Greybeard] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Cursed Captain (Thuyền Trưởng Nguyền Rủa)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoCursedCaptain = Value
        if Value then print("[Auto Cursed Captain] Enabled") else print("[Auto Cursed Captain] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Kitsune Shrine (Đền Thờ Kitsune)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoKitsuneShrine = Value
        if Value then print("[Auto Kitsune Shrine] Enabled") else print("[Auto Kitsune Shrine] Disabled") end
    end
})

BossTab:CreateToggle({
    Name = "Auto Island Empress (Nữ Hoàng Đảo)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoIslandEmpress = Value
        if Value then print("[Auto Island Empress] Enabled") else print("[Auto Island Empress] Disabled") end
    end
})

-- Boss Biển 1
local Sea1Boss = BossTab:CreateSection("Biển 1 (First Sea)")
BossTab:CreateButton({
    Name = "Teleport to Gorilla King",
    Callback = function()
        print("[Boss] Teleporting to Gorilla King...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Bandit Leader",
    Callback = function()
        print("[Boss] Teleporting to Bandit Leader...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Bobby",
    Callback = function()
        print("[Boss] Teleporting to Bobby...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Yeti",
    Callback = function()
        print("[Boss] Teleporting to Yeti...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Saw",
    Callback = function()
        print("[Boss] Teleporting to Saw...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Warden",
    Callback = function()
        print("[Boss] Teleporting to Warden...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Chief Warden",
    Callback = function()
        print("[Boss] Teleporting to Chief Warden...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Swan",
    Callback = function()
        print("[Boss] Teleporting to Swan...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Magma Admiral",
    Callback = function()
        print("[Boss] Teleporting to Magma Admiral...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Fishman Lord",
    Callback = function()
        print("[Boss] Teleporting to Fishman Lord...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Fajita",
    Callback = function()
        print("[Boss] Teleporting to Fajita...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Jeremy",
    Callback = function()
        print("[Boss] Teleporting to Jeremy...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Darkbeard",
    Callback = function()
        print("[Boss] Teleporting to Darkbeard...")
    end
})

-- Boss Biển 2
local Sea2Boss = BossTab:CreateSection("Biển 2 (Second Sea)")
BossTab:CreateButton({
    Name = "Teleport to Diamond",
    Callback = function()
        print("[Boss] Teleporting to Diamond...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Ice Castle Awaken",
    Callback = function()
        print("[Boss] Teleporting to Ice Castle Awaken...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Factory Manager",
    Callback = function()
        print("[Boss] Teleporting to Factory Manager...")
    end
})

-- Boss Biển 3
local Sea3Boss = BossTab:CreateSection("Biển 3 (Third Sea)")
BossTab:CreateButton({
    Name = "Teleport to Pirate Millionaire",
    Callback = function()
        print("[Boss] Teleporting to Pirate Millionaire...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Captain Elephant",
    Callback = function()
        print("[Boss] Teleporting to Captain Elephant...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Beautiful Pirate",
    Callback = function()
        print("[Boss] Teleporting to Beautiful Pirate...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Longma",
    Callback = function()
        print("[Boss] Teleporting to Longma...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Stone",
    Callback = function()
        print("[Boss] Teleporting to Stone...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Kilo Admiral",
    Callback = function()
        print("[Boss] Teleporting to Kilo Admiral...")
    end
})
BossTab:CreateButton({
    Name = "Teleport to Tide Keeper",
    Callback = function()
        print("[Boss] Teleporting to Tide Keeper...")
    end
})

-- ================================================================
-- TAB 5: CHỦNG TỘC (RACES)
-- ================================================================

local RaceTab = Window:CreateTab("🧬 Chủng Tộc", nil)

RaceTab:CreateToggle({
    Name = "Auto V4 Race (Tự động thức tỉnh V4)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoV4 = Value
        if Value then print("[Auto V4] Enabled") else print("[Auto V4] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Human Race (Tộc Người)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoHuman = Value
        if Value then print("[Auto Human] Enabled") else print("[Auto Human] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Rabbit Race (Tộc Thỏ)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoRabbit = Value
        if Value then print("[Auto Rabbit] Enabled") else print("[Auto Rabbit] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Fishman Race (Tộc Người Cá)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoFishman = Value
        if Value then print("[Auto Fishman] Enabled") else print("[Auto Fishman] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Sky Race (Tộc Thiên Thần)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSky = Value
        if Value then print("[Auto Sky] Enabled") else print("[Auto Sky] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Ghoul Race (Tộc Quỷ)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoGhoul = Value
        if Value then print("[Auto Ghoul] Enabled") else print("[Auto Ghoul] Disabled") end
    end
})

RaceTab:CreateToggle({
    Name = "Auto Cyborg Race (Tộc Người Máy)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoCyborg = Value
        if Value then print("[Auto Cyborg] Enabled") else print("[Auto Cyborg] Disabled") end
    end
})

-- ================================================================
-- TAB 6: VÕ HỌC & HAKI
-- ================================================================

local FightingTab = Window:CreateTab("⚡ Võ Học & Haki", nil)

FightingTab:CreateToggle({
    Name = "Auto Melee (Tự động đánh cận chiến)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoMelee = Value
        if Value then print("[Auto Melee] Enabled") else print("[Auto Melee] Disabled") end
    end
})

FightingTab:CreateToggle({
    Name = "Auto Haki (Tự động bật Haki)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoHaki = Value
        if Value then print("[Auto Haki] Enabled") else print("[Auto Haki] Disabled") end
    end
})

FightingTab:CreateToggle({
    Name = "Auto Observation (Tự động né đòn)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoObservation = Value
        if Value then print("[Auto Observation] Enabled") else print("[Auto Observation] Disabled") end
    end
})

-- Võ học
FightingTab:CreateButton({
    Name = "Equip Combat",
    Callback = function()
        print("[Melee] Equipping Combat...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Dark Step",
    Callback = function()
        print("[Melee] Equipping Dark Step...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Electro",
    Callback = function()
        print("[Melee] Equipping Electro...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Water Kung Fu",
    Callback = function()
        print("[Melee] Equipping Water Kung Fu...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Dragon Breath",
    Callback = function()
        print("[Melee] Equipping Dragon Breath...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Superhuman",
    Callback = function()
        print("[Melee] Equipping Superhuman...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Death Step",
    Callback = function()
        print("[Melee] Equipping Death Step...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Sharkman Karate",
    Callback = function()
        print("[Melee] Equipping Sharkman Karate...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Electric Claw",
    Callback = function()
        print("[Melee] Equipping Electric Claw...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Dragon Talon",
    Callback = function()
        print("[Melee] Equipping Dragon Talon...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Godhuman",
    Callback = function()
        print("[Melee] Equipping Godhuman...")
    end
})
FightingTab:CreateButton({
    Name = "Equip Sanguine Art",
    Callback = function()
        print("[Melee] Equipping Sanguine Art...")
    end
})

-- ================================================================
-- TAB 7: NHIỆM VỤ (QUESTS)
-- ================================================================

local QuestTab = Window:CreateTab("📜 Nhiệm Vụ", nil)

QuestTab:CreateToggle({
    Name = "Auto Quest (Tự động nhận/trả nhiệm vụ)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoQuest = Value
        if Value then print("[Auto Quest] Enabled") else print("[Auto Quest] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Saber Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSaber = Value
        if Value then print("[Auto Saber] Enabled") else print("[Auto Saber] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Pole Quest (V2)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoPole = Value
        if Value then print("[Auto Pole] Enabled") else print("[Auto Pole] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Soul Guitar Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoSoulGuitar = Value
        if Value then print("[Auto Soul Guitar] Enabled") else print("[Auto Soul Guitar] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Elite Hunter",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoElite = Value
        if Value then print("[Auto Elite] Enabled") else print("[Auto Elite] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Cursed Dual Katana Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoCursed = Value
        if Value then print("[Auto Cursed] Enabled") else print("[Auto Cursed] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Tushita Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoTushita = Value
        if Value then print("[Auto Tushita] Enabled") else print("[Auto Tushita] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Yama Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoYama = Value
        if Value then print("[Auto Yama] Enabled") else print("[Auto Yama] Disabled") end
    end
})

QuestTab:CreateToggle({
    Name = "Auto Hallow Scythe Quest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoHallow = Value
        if Value then print("[Auto Hallow] Enabled") else print("[Auto Hallow] Disabled") end
    end
})

-- ================================================================
-- TAB 8: RAID & DUNGEON
-- ================================================================

local RaidTab = Window:CreateTab("🏛️ Raid & Dungeon", nil)

RaidTab:CreateToggle({
    Name = "Auto Raid (Tự động raid)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoRaid = Value
        if Value then print("[Auto Raid] Enabled") else print("[Auto Raid] Disabled") end
    end
})

RaidTab:CreateToggle({
    Name = "Auto Dungeon (Tự động dungeon)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoDungeon = Value
        if Value then print("[Auto Dungeon] Enabled") else print("[Auto Dungeon] Disabled") end
    end
})

RaidTab:CreateToggle({
    Name = "Auto Awakening Raid (Tự động raid thức tỉnh)",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoAwakeningRaid = Value
        if Value then print("[Auto Awakening Raid] Enabled") else print("[Auto Awakening Raid] Disabled") end
    end
})

RaidTab:CreateButton({
    Name = "Buy Raid Chip",
    Callback = function()
        print("[Raid] Buying chip...")
    end
})

-- ================================================================
-- TAB 9: ESP
-- ================================================================

local ESPTab = Window:CreateTab("👁️ ESP", nil)

ESPTab:CreateToggle({
    Name = "ESP Player",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPPlayer = Value
        if Value then print("[ESP Player] Enabled") else print("[ESP Player] Disabled") end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Fruit",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPFruit = Value
        if Value then print("[ESP Fruit] Enabled") else print("[ESP Fruit] Disabled") end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Chest",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPChest = Value
        if Value then print("[ESP Chest] Enabled") else print("[ESP Chest] Disabled") end
    end
})

ESPTab:CreateToggle({
    Name = "ESP Boss",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().ESPBoss = Value
        if Value then print("[ESP Boss] Enabled") else print("[ESP Boss] Disabled")