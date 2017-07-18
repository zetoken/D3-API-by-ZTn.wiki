Welcome to the D3-API-by-ZTn wiki!

This project, dedicated to the game Diablo 3, is divided into 5 parts:

* **D3 API by ZTn**: an object oriented API written in C# allowing to retrieve Diablo 3 profile information from blizzard site.
* **D3 Calculator Library**: a library allowing to compute DPS, hit points, etc from worn items
* **D3 Profile Explorer**: a GUI application allowing to retrieve profile datas and show all of them in a tree.
* **D3 Profile Explorer Light**: a GUI application allowing to quickly show heroes and their items, to access the calculator and the previous "raw" explorer.
* **D3 Calculator**: a GUI plugin allowing to view and edit worn items of heroes and followers and to compute final characteristics.

(Note: in D3 Profile Explorer, right clicking on underline nodes allows to retrieve more detailed informations.)

[See some screenshots](wiki/Screenshots) of the applications.

An example project (D3 API example) shows the API in action.

[See a simple demonstration](wiki/D3-API-by-ZTn-in-action) of the API.

For now, the following API functions are available:
* Get career from a battle tag
* Get hero informations
* Get Item informations
* Cache mechanism for offline use
* DPS, HP, defense and various stats calculator
* Skill bonuses are taken into account (those I think are most used, it's easy to implement others)
* Icons can be downloaded (from skills and items)
* Set items and bonuses are taken into account

* Android application based on this API/calculator is being developed ([D3 Android by ZTn](https://github.com/zetoken/D3-Android-by-ZTn))

On the to do list:
* Write a documentation for the API !
* Small user guide for D3 Profile Explorer ?
* User friendly application
* Save and load edited items
* ... and more (and not enough time :p )!

Be free to comment, review and use this tools!