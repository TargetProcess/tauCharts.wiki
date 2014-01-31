```
    var Tooltip = {
        init: function(trigger, verbose){
            /* constructor */
        },

        click: function (context, tools) {
            /* click handler */
        },

        /* other handlers */
    };

    /* register plugin */
    tau.plugins.add('tooltip', Tooltip);

    /* use plugin */
    chart.plugins(tau.plugins.tooltip('click', true))
```

### Some tips on using parameters passed to handlers:
`render: function (context, tools)`
* `tools.d3` d3 selection for chart container to draw something on top of chart
* `tools.d3.layout('width|height')` chart area actual width or height
* `tools.d3.mapper` data mapper from business area to chart representation
* `tools.d3.mapper('%propertyname%').domain()` set or range of property values displayed on chart

```
mouseover: function (context, tools)
mouseout: function (context, tools)
click: function (context, tools)
```
* `tools.element` d3 selection containing particular elements caused an event
* `context.datum` data item bound to elements caused an event

See plugin examples [here](https://github.com/TargetProcess/tauCharts/tree/master/plugins)