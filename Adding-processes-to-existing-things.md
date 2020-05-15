If you want to add a fermentation (or similar) process to an already existing building - this will usually be the Universal Fermenter itself - you will want to add your process with a patch operation.

Example: Adding the blueberry wine from the blueberries mod to the Universal Fermenter from this mod
```xml
  <Operation Class="PatchOperationAdd">
    <xpath>Defs/ThingDef[defName = "UniversalFermenter"]/comps/li[@Class="UniversalFermenter.CompProperties_UniversalFermenter"]/processes</xpath>
    <value>
      <li>
        <thingDef>BlueberryWine</thingDef>
        <ingredientFilter>
          <thingDefs>
            <li>Mash</li>
          </thingDefs>
        </ingredientFilter>
        <processDays>15</processDays>
      </li>
    </value>
  </Operation>
```

To learn more about the structure you can look at [Features](https://github.com/Syrchalis/UniversalFermenter/wiki/Features).