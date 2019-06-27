# Spawn a weapon

## I. First choice
>Use the map/gun editor. 


***

## II. Second choice
>Open your map (xml)

### 1. Add your item to the xml (gun)

DTD : 

```
<!ELEMENT information (item*,...)>
<!ELEMENT item (usable|gun|melee|shotgun|usabletimer)>
```
```
<!ELEMENT gun (vector, vector, vector, entities?)>
<!ATTLIST gun	
				 name CDATA #REQUIRED
				 weight CDATA #REQUIRED
				 pathSprite CDATA #REQUIRED
				 soundPickup CDATA #REQUIRED
				 cooldown CDATA #REQUIRED
				 uses CDATA #REQUIRED
				 animPath CDATA #REQUIRED
				 warmupDuration CDATA #REQUIRED
				 soundWarmup CDATA #REQUIRED
				 bangSound CDATA #REQUIRED
				 noAmmoSound CDATA #REQUIRED
				 bulletType CDATA #REQUIRED
				 bulletSpeed CDATA #REQUIRED
				 damage CDATA #REQUIRED
				 cannonLength CDATA #REQUIRED
				 recoil CDATA #REQUIRED
				 thrust CDATA #REQUIRED>
```

Example : 

```xml
<map>
	<information>
		<item>
			<gun name="minigun" weight="43"
				pathSprite="data/weapons/Minigun_1.png" soundPickup="GunCock_02"
				cooldown="0.015" uses="350" animPath="" warmupDuration="0.3"
				soundWarmup="warmup_minigun_01" bangSound="Bang1"
				noAmmoSound="no_ammo_01" bulletType="0" bulletSpeed="40" damage=".5"
				cannonLength="1.9" recoil="0.2" thrust="1.5">

				<vector use="handPosL" x="-.8" y="-.1" />
				<vector use="handPosR" x="0" y="-.28" />
				<vector use="extent" x="1" y="0.2" />
			</gun>
		</item>
                  …
</information>
```
😄 Congrulation you have create a gun for your map !!! ( a 'minigun' with a weight of 43, with the sprite : Minigun_1.png and you add a lot of sound for this new gun )

( /!\ for the sound it is not the path just the name without the extention .ogg)

Now you have ta add it to a spawner.

### 2. Add your gun to a spawn 

DTD : 

``` 
<!ELEMENT entities (entity|spawn|rigid|mesh|directionalLight|pointLight|text|static|kinematic|jointPin)*>
<!ELEMENT spawn (vector, itemRef*,entities?)>
<!ATTLIST spawn playerSpawn (false|true) "true" cooldown CDATA #REQUIRED>
```
Example : 
>Into a spawn
```xml
<entities>
	<spawn playerSpawn="true" cooldown="5">  
			<vector x="0" y="-10" use="position" /> //position
		->	<itemRef item="minigun" proba="1" />    <-
			<itemRef item="assault" proba="1" />
			<itemRef item="grenade_launcher" proba="1" />
			<itemRef item="ion" proba="1" />
			<itemRef item="shotgun" proba="1" />
			<itemRef item="stargun" proba="1" />
			<itemRef item="kata" proba="1" />
			<entities>
				<mesh src="data/meshes/item_pickup/weapon_pickup_ceiling.obj">
					<vector use="position" x="0" y="-1" z="0" />
					<vector use="rotation" x="0" y="0" z="0" />
					<vector use="scale" x=".75" y=".75" z=".75" />
				</mesh>
			</entities>
		</spawn>
                   …
</entities>
```
🥇  Congrulation you add a gun to this spawner with a probability of 1 to spawn !!!



***
Other items to spawn : 

Create a Shotgun : The same but not the same effect

```xml
<item>
			<shotgun name="shotgun" weight="100"
				pathSprite="data/weapons/shotgun1.png" soundPickup="GunCock_02"
				cooldown="1.2" uses="8" animPath="" warmupDuration="0"
				soundWarmup="" bangSound="bang_shotgun_01" noAmmoSound="no_ammo_01"
				multiShot="25" dispersion="0.18" bulletType="0" bulletSpeed="45"
				damage="2" cannonLength=".6" recoil="2" thrust="25.00">

				<vector use="handPosL" x="-.65" y=".15" />
				<vector use="handPosR" x=".067" y=".125" />
				<vector use="extent" x="1" y="0.2" />
			</shotgun>
</item>
```

DTD of a shotgun : 

```
<!ELEMENT shotgun (vector, vector , vector, entities?)>
<!ATTLIST shotgun	
				 name CDATA #REQUIRED
				 weight CDATA #REQUIRED
				 pathSprite CDATA #REQUIRED
				 soundPickup CDATA #REQUIRED
				 cooldown CDATA #REQUIRED
				 uses CDATA #REQUIRED
				 animPath CDATA #REQUIRED
				 warmupDuration CDATA #REQUIRED
				 soundWarmup CDATA #REQUIRED
				 bangSound CDATA #REQUIRED
				 noAmmoSound CDATA #REQUIRED
				 bulletType CDATA #REQUIRED
				 bulletSpeed CDATA #REQUIRED
				 damage CDATA #REQUIRED
				 cannonLength CDATA #REQUIRED
				 recoil CDATA #REQUIRED
				 thrust CDATA #REQUIRED
				 multiShot CDATA #REQUIRED
				 dispersion CDATA #REQUIRED>
```









Create a meleeWeapon : Easier

attribut : name, soundWarmup, animPath, uses, weight, warmupDuration, pathSprite, damage, soundPickup, cooldown, bangSound
balises : 2 vecteur for the position of hand and one for the extent

```xml
<item>
         <melee name="" soundWarmup="" animPath="" uses="" weight="" warmupDuration="" pathSprite="" damage="" soundPickup="" cooldown="" bangSound="">
		<vector x="" y=""/>
		<vector x="" y=""/>
		<vector x="" y=""/>
		<entities>...</entities>
         </melee>
</item>
```
melee DTD : 
```<!ELEMENT melee (vector, vector, vector, entities?)>
<!ATTLIST melee 
				 name CDATA #REQUIRED
				 weight CDATA #REQUIRED
				 pathSprite CDATA #REQUIRED
				 soundPickup CDATA #REQUIRED
				 cooldown CDATA #REQUIRED
				 uses CDATA #REQUIRED
				 animPath CDATA #REQUIRED
				 warmupDuration CDATA #REQUIRED
				 soundWarmup CDATA #REQUIRED
				 bangSound CDATA #REQUIRED
				 damage CDATA #REQUIRED>
```
DTD of other :

```
<!-- Items allowed -->
<!ELEMENT usable (vector, vector, entities?)>
<!ATTLIST usable
				 name CDATA #REQUIRED
				 weight CDATA #REQUIRED
				 pathSprite CDATA #REQUIRED
				 soundPickup CDATA #REQUIRED
				 cooldown CDATA #REQUIRED
				 uses CDATA #REQUIRED
				 animPath CDATA #REQUIRED
				 warmupDuration CDATA #REQUIRED
				 soundWarmup CDATA #REQUIRED
				 bangSound CDATA #REQUIRED>
				 

				 
<!ELEMENT usabletimer (vector, vector, vector, entities?)>
<!ATTLIST usabletimer
				 name CDATA #REQUIRED
				 weight CDATA #REQUIRED
				 pathSprite CDATA #REQUIRED
				 soundPickup CDATA #REQUIRED
				 cooldown CDATA #REQUIRED
				 duration CDATA #REQUIRED
				 animPath CDATA #REQUIRED
				 warmupDuration CDATA #REQUIRED
				 soundWarmup CDATA #REQUIRED
				 bangSound CDATA #REQUIRED>
				 
```