### Weightage for the stated objective
|Sr.No|Objectives|Weightage|
|-----|----------|---------|
|1.|Entertainment based|9|
|2.|Portable|7|
|3.|safety|5|
|4.|Attractive|3|

## PUGH Chart
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Entertainment based|9|Datum|0|0|0|
|Portable|7|Datum|++|-|-|
|safety|5|Datum|0|0|0|
|Attractive|3|Datum|++|-|--|
|**+Score**||0|20|0|0|
|**-Score**||0|0|-10|-13|
|**Total**||0|20|-10|-13|



## Justifications
|Design Idea No.|Objective|Score|Justification|
|---------------|---------|-----|-------------|
|**1**|Entertainment based|Datum|---|
||Portable|Datum|---|
||safety|Datum|---|
||Attractive|Datum|---|
|**2**|Entertainment based|0|The game and entertainment same as datum.|
||Portable|14|The design has 6 wheel movement making it more stable and better than datum which has only 4 wheel movement|
||safety|0|The design is very safe as that of datum.|
||Attractive|6|The design is very attractive and challenges people to play the game.|
|**3**|Entertainment based|0|The game and entertainment is same as datum.|
||Portable|-7|The given design is not portable unlike datum .|
||safety|0|The design is very safe as that of datum.|
||Attractive|-3|The Design has a normal theme.|
|**4**|Entertainment based|0|The game and entertainment is same as datum.|
||Portable|-7|The given design is not portable unlike datum. |
||safety|0|The design is very safe as that of datum.|
||Attractive|-6|The shape of the design is not as compact as of datum and has no theme.|

**The best Selected Design is Idea 2**


![](https://user-images.githubusercontent.com/47136633/53195938-c0143c00-363c-11e9-81f4-ecc2db179403.jpeg)


## Glass Box Representation
![](https://user-images.githubusercontent.com/47136633/53196491-3b2a2200-363e-11e9-966f-815947df9f00.png)

## Glass Box with Clustering
![](https://user-images.githubusercontent.com/47136633/53195698-36646e80-363c-11e9-837d-ba5a4621c4a3.png)

## Function Tree vs Component Hierarchy
![](https://user-images.githubusercontent.com/47136633/53195819-84797200-363c-11e9-818a-9682c469298b.png)


## Identified Sub Systems List:
|Sl.No|Sub System Name|
|-----|---------------|
|1|Activation Unit|
|2|Time and Gameplay Unit|
|3|Dispensing Unit|

## Interaction Details

### Activation Unit
||**Time and Gameplay Unit**|**Dispensing Unit**|
|-|-----------|------------|
|**Energy Interaction**|0|0|
|**Data Interaction**|1|0|
|**Material Interaction**|0|0|
|**Spatial Interaction**|1|0|

### Explanation:
The activation unit authenticates the coin and gives data to the time and game-play unit to start the game(**Data Interaction**) and also switches on the motor(**Spatial Interaction**).


### Time and Gameplay Unit
||**Activation Unit**|**Dispensing Unit**|
|-|-----------|------------|
|**Energy Interaction**|0|0|
|**Data Interaction**|1|0|
|**Material Interaction**|0|0|
|**Spatial Interaction**|0|1|

### Explanation:
 The time and game-play unit gives data to the activation unit to restart the activation process again if the game is lost(**Data Interaction**) and it also starts the dispensing motor if the game is won(**Spatial Interaction**).


### Dispensing Unit

||**Activation Unit**|**Time and Gameplay Unit**|
|-|-----------|------------|
|**Energy Interaction**|0|0|
|**Data Interaction**|1|0|
|**Material Interaction**|0|0|
|**Spatial Interaction**|0|0|

### Explanation:
The dispensing unit after winning the game gives data about completion of game and to restart the activation process again(**Data Interaction**) .



