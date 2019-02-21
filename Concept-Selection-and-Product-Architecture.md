### Weightage for the stated objective
|Sr.No|Objectives|Weightage|
|-----|----------|---------|
|1.|Entertainment based|8|
|2.|Portable|6|
|3.|safety|5|
|4.|Attractive|2|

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
|**2**|Entertainment based|18||
||Portable|14||
||safety|0||
||Attractive|6||
|**3**|Entertainment based|9||
||Portable|-7||
||safety|0||
||Attractive|-3||
|**4**|Entertainment based|9||
||Portable|-7||
||safety|0||
||Attractive|-6||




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



