# **Wiki Attached Effects**
1. Register
   - 1.1. Properties
2. Creature
   - 2.1. UIcreature
   - 5.2. Creature
3. Items
4. Widget
5. Particles
6. Server Connection
   - 5.1. TFS  : Optimized tfs by SaiyansKing https://github.com/mehah/forgottenserver-optimized
   - 5.2. Tfs 1.5 https://github.com/kokekanon/forgottenserver-downgrade/pull/2
   - 5.2. Canary 


***

# 1.- Register
https://github.com/mehah/otclient/blob/main/modules/game_attachedeffects/effects.lua

##    - 1.1.Properties

**ThingCategoryEffect**: 

![image](https://github.com/Nottinghster/otclient/assets/114332266/478dc4d0-76a0-4789-bb4a-e74926da28eb)

**ThingCategoryCreature** : 

![image](https://github.com/Nottinghster/otclient/assets/114332266/2ae93421-f8bf-44d3-897b-8c6f7ec6e625)

**ThingExternalTexture**: are images in Png | Apng https://github.com/mehah/otclient/tree/main/data/images/game/effects

 ![image](https://github.com/Nottinghster/otclient/assets/114332266/3f275da4-4e93-49d3-88c6-b8e4da42d14a)


```lua
--[[`
    `register(id, name, thingId, thingType, config)`
    `config = {`
        `speed, disableWalkAnimation, shader, drawOnUI, opacity`
        `duration, loop, transform, hideOwner, size{width, height}`
        `offset{x, y, onTop}, dirOffset[dir]{x, y, onTop},`
        `light { color, intensity}, drawOrder(only for tiles),`
        `bounce{minHeight, height, speed}`
        `onAttach, onDetach`
    `}`
`]]
```
--


_speed_:

![Secuencia 01_1](https://github.com/Nottinghster/otclient/assets/114332266/7147c213-f107-4771-b07b-6ab8ba57d0dc)


_disableWalkAnimation_

![Secuencia 01](https://github.com/Nottinghster/otclient/assets/114332266/88057e65-765c-4245-abbe-cafde924cf09)


_shader_

![shader](https://github.com/Nottinghster/otclient/assets/114332266/cc807e0c-129b-431d-b000-76af9ae86d67)

_drawOnUI_

IDK

_opacity_

![Secuencia 01_2](https://github.com/Nottinghster/otclient/assets/114332266/b44bd6ec-cbdc-41b3-882a-7e58cd75c06d)

_duration_

_transform_

![save](https://github.com/Nottinghster/otclient/assets/114332266/6ece92d1-ed33-456e-bf9f-4b0d5fb07607)


_loop_

idk

_hideOwner_

![Secuencia 01_5](https://github.com/Nottinghster/otclient/assets/114332266/14f31412-e103-43d2-b0d9-e9c273274b17)

_size (only textures)_

![Secuencia 01_3](https://github.com/Nottinghster/otclient/assets/114332266/9576f03d-09a4-4cfc-aeed-93f5347a670d)

_offset (only textures)_

_dirOffset (only ThingCategoryCreature , ThingCategoryEffect)_

horizontal

![Secuencia 01_7](https://github.com/Nottinghster/otclient/assets/114332266/5ac6aa7d-76a5-4bf9-b9ca-05c55f7f97c5)

vertical

![Y](https://github.com/Nottinghster/otclient/assets/114332266/107cd718-9706-43db-b08e-ced04f7c2626)

_light_

_drawOrder_

_bounce_

![2222](https://github.com/Nottinghster/otclient/assets/114332266/782e0fcf-b1cf-451e-b102-d7e7943bd50b)

_onAttach_

_onDetach_

# 2. Creature
##   - 2.1. Widget:

```lua
  UICreature
    id: creature
    anchors.top: XXXXX.top
    anchors.left: XXXXX.left
    anchors.bottom: XXXXX.bottom
    size: 32 32 
```

```lua
UICreature:getCreature():attachEffect(g_attachedEffects.getById(ID))
```
![image](https://github.com/Nottinghster/otclient/assets/114332266/b819d865-6437-4e15-bce0-92dfb59de3fd)


##   - 2.2. Creature:
```lua
local creature = g_map.getCreatureById(Creature_ID)
if creature  then
     creature:attachEffect(g_attachedEffects.getById(ID))
end
```
**or**

```lua
 g_game.getLocalPlayer():attachEffect(g_attachedEffects.getById(ID))
```

# 3. Items

```lua
UIitem:getItem():setShader("Outfit - Outline")
```
![image](https://github.com/Nottinghster/otclient/assets/114332266/34a30a57-3502-4503-b9ec-1a53be85d8d6)

# 4. Widget

```lua
local tile = g_map.getTile(g_game.getLocalPlayer():getPosition())
local widget = g_ui.createWidget('Panel')
widget:setSize({width = 90,height = 22})
widget:setText("OTC Redemption")
widget:setFont("terminus-10px")
widget:setBackgroundColor('#111111cc')
widget:setMarginBottom(40)
tile:attachWidget(widget)
```

https://github.com/Nottinghster/otclient/assets/114332266/9ee58399-5832-42e3-acc9-f15c6cd831fd



# 5.- Particles 

**IDK**

# 6.- Server Connection

##   - 6.1. TFS  : Optimized tfs by SaiyansKing https://github.com/mehah/forgottenserver-optimized

`creature:attachEffectById(<effect id>, <temporary>(true | false)) -- Temporary = does not save in character`


##   - 6.2. TFS 1.5: https://github.com/kokekanon/forgottenserver-downgrade
  ```lua
player:setMapShader(shaderName, [temporary])
player:getMapShader()

creature:setShader(shaderName)
creature:getShader()
creature:detachEffectById(effectId)
creature:attachEffectById(effectId, [temporary])
```

```xml
<monster name="Orc" nameDescription="an orc" race="blood" experience="25" speed="150" manacost="300" raceId="5" shaderEffect = "Outfit - Rainbow" auraEffect = "8" wignsEffect ="11" rayosEffect="7" >

```
![image](https://github.com/Nottinghster/otclient/assets/114332266/2f1d0b35-f3c1-4c92-a876-b936db3c11b7)


> [!IMPORTANT]
> Active features OTC

```lua
    g_game.enableFeature(GameCreatureAttachedEffect) 

```
##   - 6.3. Canary 13.32 : 