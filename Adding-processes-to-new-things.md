If you want to add a fermentation (or similar) process to a new building - this will usually be one you defined - you will want to add your process directly in the comps of your building.

This is the general structure for the comp:
```xml
    <comps>
      <li Class="UniversalFermenter.CompProperties_UniversalFermenter">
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
Refer to [Features](https://github.com/Syrchalis/UniversalFermenter/wiki/Features) for details.