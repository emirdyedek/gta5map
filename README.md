# GTA V MAP LEAFLET 
GTA V MAP LEAFLET is a MAP  based on LEAFLET.

## Features

* Easy to use
* Custom Icons
* 3 Map Style(Atlas,Satellite,Grid)

## 🇹🇷 Türkçe Kullanım

### FiveM Canlı Harita Entegrasyonu

Bu haritayı FiveM sunucunuzda canlı oyuncu takibi için kullanabilirsiniz.

#### Harita URL'leri

Projenizi GitHub'a yükledikten sonra, harita dosyalarınıı şu şekilde erişilebilir hale getirin:

**GitHub Pages ile Yayınlama:**
1. GitHub repo ayarlarından "Settings" > "Pages" bölümüne gidin
2. "Source" kısmından "main" branch'i seçin
3. Save'e tıklayın
4. Siteniz şu adreste yayınlanacaktır: `https://emirdyedek.github.io/gta5map`

**Harita Kullanımı:**
```javascript
// FiveM scriptinizden bu URL'i kullanın
var mapUrl = "https://emirdyedek.github.io/gta5map";
```

#### Koordinat Dönüşümü (FiveM → Harita)

FiveM'deki GTA V koordinatlarını harita koordinatlarına çevirmek için:

```javascript
// FiveM tarafında (Lua)
function ConvertToMap(x, y)
    -- X ve Y ters çevrilir
    return y, x
end

-- Örnek kullanım
local playerPos = GetEntityCoords(PlayerPedId())
local mapX, mapY = ConvertToMap(playerPos.x, playerPos.y)
```

#### Canlı Oyuncu Takibi İçin Örnek Sistem

**1. FiveM Server (Lua) - Oyuncu pozisyonlarını gönder:**
```lua
-- server.lua
RegisterServerEvent('map:updatePosition')
AddEventHandler('map:updatePosition', function()
    local playerId = source
    local playerPed = GetPlayerPed(playerId)
    local coords = GetEntityCoords(playerPed)
    
    TriggerClientEvent('map:receivePositions', -1, {
        id = playerId,
        name = GetPlayerName(playerId),
        x = coords.x,
        y = coords.y,
        z = coords.z
    })
end)

-- Her 1 saniyede bir pozisyon güncellemesi iste
Citizen.CreateThread(function()
    while true do
        Citizen.Wait(1000)
        TriggerClientEvent('map:requestUpdate', -1)
    end
end)
```

**2. FiveM Client (Lua) - Pozisyon gönder:**
```lua
-- client.lua
RegisterNetEvent('map:requestUpdate')
AddEventHandler('map:requestUpdate', function()
    TriggerServerEvent('map:updatePosition')
end)
```

**3. Web Harita (JavaScript) - Oyuncuları göster:**
```javascript
// script.js içinde bu kodu ekleyin

var playerMarkers = {}; // Oyuncu marker'larını saklayacak

// WebSocket veya HTTP ile FiveM'den veri alın
function updatePlayerPosition(playerData) {
    // Koordinatları dönüştür (X ve Y ters)
    var mapY = playerData.x;
    var mapX = playerData.y;
    
    // Eğer oyuncu marker'ı yoksa oluştur
    if (!playerMarkers[playerData.id]) {
        playerMarkers[playerData.id] = L.marker([mapX, mapY], {
            icon: customIcon('player') // blips/player.png olmalı
        }).addTo(mymap).bindPopup(playerData.name);
    } else {
        // Varsa pozisyonunu güncelle
        playerMarkers[playerData.id].setLatLng([mapX, mapY]);
    }
}

// Oyuncu haritadan ayrıldığında
function removePlayer(playerId) {
    if (playerMarkers[playerId]) {
        mymap.removeLayer(playerMarkers[playerId]);
        delete playerMarkers[playerId];
    }
}
```

#### NUI (FiveM Web Panel) Entegrasyonu

FiveM içinde bu haritayı açmak için:

```lua
-- client.lua
RegisterCommand('map', function()
    SetNuiFocus(true, true)
    SendNUIMessage({
        type = "openMap"
    })
end)

-- NUI Callback
RegisterNUICallback('closeMap', function(data, cb)
    SetNuiFocus(false, false)
    cb('ok')
end)
```

#### API Endpointleri (Önerilen)

FiveM sunucunuzda HTTP endpoint oluşturun:

```lua
-- server.lua
SetHttpHandler(function(req, res)
    if req.path == '/players' then
        local players = {}
        
        for _, playerId in ipairs(GetPlayers()) do
            local ped = GetPlayerPed(playerId)
            local coords = GetEntityCoords(ped)
            
            table.insert(players, {
                id = playerId,
                name = GetPlayerName(playerId),
                x = coords.x,
                y = coords.y
            })
        end
        
        res.writeHead(200, {["Content-Type"] = "application/json"})
        res.send(json.encode(players))
    end
end)
```

Web haritasından veri çek:
```javascript
// Her 2 saniyede bir oyuncu pozisyonlarını güncelle
setInterval(function() {
    fetch('http://YOUR_SERVER_IP:30120/players')
        .then(response => response.json())
        .then(players => {
            players.forEach(player => {
                updatePlayerPosition(player);
            });
        });
}, 2000);
```

---

## Dependencies
Map Styles
```
  https://mega.nz/file/UKo0wI4A#hDZV1RE-KU0rF2BePRjaKQfwWVBvWbsBVAFmM7yWvo8
```
Leaflet
```
 https://leafletjs.com/
```
## Install
```
  Extract map styles in source folder
```
## How to use
Create blip
The coordinates are inverted X will be Y and Y will be X.
```
var X  = 0;
var Y = 0;
L.marker([Y,X], {icon: customIcon(1)}).addTo(Icons["Example"]).bindPopup("I am here.");
```
How use CustomIcon
The parameter in the customIcon function is the name of the .png picture in the blips folder
```
For /blips/1.png we will use customIcon(1)}
```
## Screenshots
| Atlas         |   Grid        |    Satellite    | 
| ------------- | ------------- | ----------------| 
| !["Atlas Screenshot"](https://cdn.discordapp.com/attachments/691276350962794496/908677027530407966/unknown.png)  | !["Grid Screebshot"](https://cdn.discordapp.com/attachments/691276350962794496/908677312109764608/unknown.png)  |    !["Satellite Screenshot"](https://cdn.discordapp.com/attachments/691276350962794496/908676688043454495/unknown.png)             | 

Custom blip
!["Customblip Screnshot"](https://cdn.discordapp.com/attachments/691276350962794496/908677500069109800/unknown.png)
## License

GTA V MAP LEAFLET is licensed under MIT License.
