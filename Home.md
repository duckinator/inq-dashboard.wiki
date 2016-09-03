# Brainstorming

* Backend: Sinatra
  * Provide everything via JSON APIs, pull everything together in the frontend
    * pros: maybe easier bc that's what all the frontend frameworks assume
    * cons: bad for SEO, difficulty making URLs work properly. latter maybe alleviated by Sinatra's ease of routing?
* Frontend
  * [Highcharts](http://www.highcharts.com/)
  * jQuery
  * Handlebars
  * Possibly React, if necessary?

Dashboards are glanceable information &mdash; for alerting you that something's wrong, or verifying that something isn't. Use a "overview, select, then dive deep" approach. In other words, provide glanceable information at the top level, and allow a way to delve deeper.

E.g., list of repos with help text -> individual repo overview -> detailed views of parts of the overview.