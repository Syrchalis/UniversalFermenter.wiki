Universal Fermenter allows many fields to be defined to change how the fermentation process works and what it is affected by.
* [Basic structure](https://github.com/Syrchalis/UniversalFermenter/wiki/Features#basic-structure)
* [Fields](https://github.com/Syrchalis/UniversalFermenter/wiki/Features#fields)
* [Other features](https://github.com/Syrchalis/UniversalFermenter/wiki/Features#other-features)

### Basic structure
To define a process you first need to add the universal fermenter comp to a building:
```xml
    <comps>
      <li Class="UniversalFermenter.CompProperties_UniversalFermenter">
        ...
      </li>
    </comps>
```
Your options here are `showProductIcon` which toggles the icon on the barrel on and off, `productIconSize` which controls the size of the icon, `barOffset` which moves the progress bar and `barScale` which scales the progress bar. The below numbers are the default values. If you want to use these you can omit these lines entirely.

After this you can add a list of processes:
```xml
    <comps>
      <li Class="UniversalFermenter.CompProperties_UniversalFermenter">
        <showProductIcon>true</showProductIcon>
        <productIconSize>(1.0, 1.0)</productIconSize>
        <barOffset>(0.0, 0.25)</barOffset>
        <barScale>(1.0, 1.0)</barScale>
        <processes>
          <li>
            ...
          </li>
          <li>
            ...
          </li>
        </processes>
      </li>
    </comps>
```
### Fields
These processes have many fields to tweak how the process works:

![](https://i.imgur.com/b4EovrE.png)

First of, **showProductIcon** is defined once per comp (outside the processes tags). If true it will show the currently selected process as icon on the building. The default value is true. If the building has only one process this value will be false. The player can turn off these icons globally in the settings as well, so feel free to leave this on.
* **barOffset** is by default (0.0, 0.25), which moves the progress bar slightly above the center. You can adjust this here if that position is impractical for your building.
```xml
    <comps>
      <li Class="UniversalFermenter.CompProperties_UniversalFermenter">

        <showProductIcon>true</showProductIcon>
        <productIconSize>(1.0, 1.0)</productIconSize>
        <barOffset>(0.0, 0.25)</barOffset>
        <barScale>(1.0, 1.0)</barScale>

        <processes>
          <li>
            <thingDef>Beer</thingDef>
            <ingredientFilter>
              <thingDefs>
                <li>Wort</li>
              </thingDefs>
            </ingredientFilter>
            <processType>SingleCombined</processType> <!-- SingleCombined, SingleSeperated or MultipleSeperated-->
            <maxCapacity>25</maxCapacity>
            <efficiency>1.0</efficiency>
            <processDays>6</processDays> <!-- in days, 60000 ticks is a day -->
            <retrievableIngredients>false</retrievableIngredients>
            <usesTemperature>true</usesTemperature>
            <temperatureIdeal>7.0~32.0</temperatureIdeal>
            <temperatureSafe>-1.0~32.0</temperatureSafe>
            <ruinedPerDegreePerHour>2.5</ruinedPerDegreePerHour> <!-- percent per degree per hour -->
            <usesQuality>false</usesQuality>
            <qualityDays>(1, 0, 0, 0, 0, 0, 0)</qualityDays>
            <speedBelowSafe>0.1</speedBelowSafe>
            <speedAboveSafe>1.0</speedAboveSafe>
            <graphicSuffix></graphicSuffix>
            <colorCoded>false</colorCoded>
            <color>(255, 255, 255)</color> <!-- 0-255 or 0.0-1.0 -->
            <customLabel></customLabel>
            <sunFactor>1.0~1.0</sunFactor>
            <rainFactor>1.0~1.0</rainFactor>
            <snowFactor>1.0~1.0</snowFactor>
            <windFactor>1.0~1.0</windFactor>
          </li>
        </processes>

      </li>
    </comps>
```
The above example is based on the vanilla beer fermentation process, most fields contain the default values.

If you don't wish to change a field you can just omit it entirely, the comp will use the default value then.

* `thingDef` defines what product is produced when the process is finished
* `ingredientFilter` works like it does for vanilla and defines what things can be put in the fermenter for this process
* `processType` defines the type of process - SingleCombined, SingleSeperated or MultipleSeperated. Explanations and examples further below.
* `maxCapacity` is the capacity for the ingredient
* `efficiency` is the conversion rate, so at a 0.5 (50%) efficiency and 20 maxCapacity you put 20 ingredient items in and get 10 product items out
* `processDays` is the duration in days the product takes to process
* `retrievableIngredients` if true destruction of the building will yield the unprocessed ingredients, otherwise they will be lost
* `usesTemperature` is either true or false, if false the building will ignore temperature
* `temperatureIdeal` is the same for ideal temperature, in this temperature range the speed will be 100%
* `temperatureSafe` defines the float range of safe temperature, syntax is `x~y` with x being the minimum safe temperature and y being the maximum safe temperature
* `ruinedPerDegreePerHour` is how fast the product gets ruined by temperature outside the safe temperature range, the value is in percent per degree per hour, so 2.5 means that the product gets ruined 2.5% per degree outside the safe temperature range per hour
* `speedBelowSafe` is the speed the product processes below the safe temperature
* `speedAboveSafe` is the speed the product processes above the safe temperature
If the temperature is between the safe and ideal temperature, the speed will be lerped between the ideal temperature speed (100%) and the speedBelowSafe or speedAboveSafe, depending on which end of the safe temperature range the temperature is.
* `usesQuality` set this to true if you want your product to get a quality based on how long it was processed
* `qualityDays` this is a series of seven numbers that define the days needed to reach a quality level, the first number is how long it takes to reach awful quality and thus the time before there is a product, to skip a quality you can set several numbers to the same value, e.g. (3, 3, 3, 6, 9, 12, 15) means after 3 days you will have a normal quality product, good after 6 days, excellent after 12 and so on, lastly - if you use the quality feature `processDays` will have no effect on the process
* `graphicSuffix` allows you to define a suffix for your building that gets used when it contains ingredients, this can be useful for open structures like drying racks where you want to display visually that it is full
* `colorCoded` only works if your building has a texture with a mask and the mask has an area for the second color defined (black = no color, red = first color, green = second color). If true the green area in the mask will be colored when this process is selected - you also need to set
`<thingClass>UniversalFermenter.Building_ColorCoded</thingClass>` see image below for how it will look like
* `color` the color that is used for this process if colorCoded is set to true
* `customLabel` allows naming the button/float menu option for the process directly, if this string is empty or not set the label of the product will be used
* `sun- rain- snow- windFactor` are speed factors depending on sunlight, rainfall, snowfall or wind, the value is lerped between the minimum and maximum possible sunlight/rain/snow/wind and the float range you enter. For example, wind can be between 0 and 3, if you enter a float range 0.5-1.0 the process will run at 50% speed when there is no wind (0), 75% at medium wind (1.5) and 100% at maximum wind (3)


Black will not be colored. Red will be colored in whatever color you set in the def or based on the 'stuff' your object is made off (for example brown for wood). Green will be colored in the color that is set for the process if `colorCoded` is true.

![](https://i.imgur.com/2g1G3Zh.png)

↓↓↓

![](https://i.imgur.com/5B8IkA8.png)

↓↓↓

![](https://i.imgur.com/weYhBIk.png)

### Process Types
`SingleCombined` works like vanilla beer. Ingredients added will be mixed with the ones inside and the progress will be averaged. For example, a barrel with 10 Wort at 50% will be at 25% after adding another 10 Wort. This is a good type for any fermenting process or processes with liquids or if your building is small and will be built a lot, like fermenting barrels.
`SingleSeperated` treats every stack that is added seperately. Using the above example 10 Wort would be at 50% and another 10 would be at 0%. 50% progress later 10 Beer can be retrieved from the barrel, leaving 10 Wort at 50% inside. This is a good setting for large buildings with high capacities and processes with clearly separable ingredients/products, like a drying rack for wood or meat.
`MultipleSeperated` allows different processes to run parallely. This makes sense for example for an oven in which different things are baked.

### Other features
* **Ingredient Transfer**
If your input item has any ingredients they will be transferred to the output item. This only works if both, input and output, have the `CompIngredients`.
* **Power & Fuel Support**
The process will halt automatically if the object uses a power, flickable or fuelable comp and it's not powered, flicked off or has no fuel.