### Mapper
Mapper is used for converting data from business domain to chart model using rules provided by user. The main idea is to rely business model as little as possible in charts for loose coupling and better flexibility.

* `mapper.domain()` see [d3.linear.domain([numbers])](https://github.com/mbostock/d3/wiki/Quantitative-Scales#wiki-linear_domain), [d3.ordinal.domain([values])](https://github.com/mbostock/d3/wiki/Ordinal-Scales#wiki-ordinal_domain) etc
* `mapper.map('x')` returns _function_ that selects value of appropriate property, scales it according to config and returns the result
* `mapper.raw('x')` return _function_ that selects raw value of appropriate property
* `mapper.map('x: %x%, y: %y%')` or `mapper.raw('x: %x%, y: %y%')` returns function that does advanced mapping by template
* `mapper.alias('color', 'key')` registers alias for particular property

### Useful stuff
* `tau.data.identity` alias for `function (d) { return d; }`