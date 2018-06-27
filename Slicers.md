As you may have read from the [Embed Configuration Details](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Embed-Configuration-Details) page, you can change slicer selection when loading a report. Using slicers APIs, You can also get and set slicer state.

You may want to read [Slicer Docs](https://docs.microsoft.com/en-us/power-bi/power-bi-visualization-slicers) about how to use slicers in Power BI.

# Slicer state

Slicer state contains the current filters applied by the slicer.
Slicers support the following types of filters:
1. Basic filters
2. Basic filters with Keys.
3. Advanced filters
4. Relative date filters.

You can read more about creating filter object on [Filters page](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Filters).

```javascript
type ISlicerFilter = IBasicFilter | IBasicFilterWithKeys | IAdvancedFilter | IRelativeDateFilter;

interface ISlicerState {
  filters: ISlicerFilter[];
}
```

# Slicer APIs

## Get Slicer state
To get a slicer state you need to [find the slicer visual](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Get-Visuals) and call a method called getSlicerState on this visual.

```javascript
visual.getSlicerState()
 .then(state => {
     ...
 });
```

## Set Slicer state
To set a slicer state you need to create a SlicerState object, [find the slicer visual](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Get-Visuals) and call a method called setSlicerState with the slicer state you created.

```javascript
visual.setSlicerState(state)
  .catch(errors => {
    // Handle error
  });
```

# Native slicers

A slicer can be shown from one of various types:

**[Categorical slicers](https://docs.microsoft.com/en-us/power-bi/desktop-slicers)**

This slicer shows a list, dropdown values (or other views), where you can select single or multiple items to filter the report accordingly.

To change a selection for these types of slicers you need to create a BasicFilter. example:

```javascript
const basicFilter = {
  $schema: "http://powerbi.com/product/schema#basic",
  target: {
    table: "Store",
    column: "Count"
  },
  operator: "In",
  values: [1,2,3,4],
  filterType: pbi.models.FilterType.BasicFilter
};

visual.setSlicerState({
    filters: [basicFilter]
});
```

[Range slicers](https://docs.microsoft.com/en-us/power-bi/desktop-slicer-numeric-range)

Range slicers support conditions like: Between, Before, After, ..
To change a selection for range slicers you need to create an AdvancedFilter. example:

```javascript
const advancedFilter: pbi.models.IAdvancedFilter = {
  $schema: "http://powerbi.com/product/schema#advanced",
  target: {
    table: "Store",
    column: "Number"
  },
  logicalOperator: "And",
  conditions: [
    {
      operator: "GreaterThanOrEqual",
      value: 30
    },
    {
      operator: "LessThan",
      value: 40
    }
  ],
  filterType: pbi.models.FilterType.AdvancedFilter
};

visual.setSlicerState({
    filters: [advancedFilter]
});
```

**[Relative date slicers](https://docs.microsoft.com/en-us/power-bi/desktop-slicer-filter-date-range)**

Relative date slicers support conditions like: Last Week, Last 5 Years, ...
To change a selection for Relative date slicers you need to create an AdvancedFilter. example:

# Custom slicers

# Limitations

