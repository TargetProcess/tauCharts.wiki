```
    var Tooltip = {
        init: function(trigger, verbose){
            /* constructor */
        },

        render: function (context, tools) {
            /* render handler */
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