# What is the GeoMapping feature?
This feature let you show on a map your results, from any of the following searches:
* [Regular Search] (https://github.com/linguisticexplorer/Linguistic-Explorer/wiki/For-regular-and-compare-results)
* [Compare Search] (https://github.com/linguisticexplorer/Linguistic-Explorer/wiki/For-regular-and-compare-results)
* [Cross Search] (https://github.com/linguisticexplorer/Linguistic-Explorer/wiki/For-cross-and-universal-implication-results)
* [Universal Implication Search] (https://github.com/linguisticexplorer/Linguistic-Explorer/wiki/For-cross-and-universal-implication-results)

On each result page you will have a toolbar like the following to map your result
[[http://s8.postimage.org/3wnjdgqad/Screen_Shot_2013_02_03_at_4_01_01_PM.png]]

## What kind of data do I need to use this feature?
In order to use the **GeoMapping** feature a special Property is required to be set in your data: the Property is called **latlong** and its value is a string of the coordinates of the Language you want to set:
```
latlong: 9.973922658150848,17.65056610107422
```

## Map Provider
As map provider we use **Google Maps**

## Legend and filtering
Each map is shown with a Legend that can be used as a filter:
[[http://s11.postimage.org/5o9slqc0z/Screen_Shot_2013_02_03_at_4_12_23_PM.png]]

Clicking a pin on the Legend you can hide/show that Pin on the Map: the row 2, for this case, has a *ghosted* pin, that means that group is hidden on the map.