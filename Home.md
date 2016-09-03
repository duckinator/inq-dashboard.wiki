# Brainstorming

* Backend: Sinatra
  * Provide everything via JSON APIs, pull everything together in the frontend
    * pros: maybe easier bc that's what all the frontend frameworks assume
    * cons: bad for SEO, difficulty making URLs work properly. latter maybe alleviated by Sinatra's ease of routing?
* Frontend
  * [Highcharts](http://www.highcharts.com/)? REALLY FREAKING EXPENSIVE. FIND SOMETHING ELSE.
  * [jQuery](https://jquery.com/)
  * [Handlebars](http://handlebarsjs.com/)
  * [React](https://facebook.github.io/react/), possibly?

Dashboards are glanceable information &mdash; for alerting you that something's wrong, or verifying that something isn't. Use a "overview, select, then dive deep" approach. In other words, provide glanceable information at the top level, and allow a way to delve deeper.

E.g., list of repos with help text -> individual repo overview -> detailed views of parts of the overview.

## Dashboard contents

Dashboard will, eventually, contain:

* number of open Issues + indicator of whether this value went up or down and by how much it's gone up/down,
* number of open Pull Requests + indicator of whether this number went up or down and by how much it's gone up/down,
* number of Pull Requests merged + indicator of whether this number went up or down,
* number of issues associated with each label, as well as the number associated with no label + trend over time,
* average Issue age + ability to view trend over time,
* average Pull Request age + ability to view trend over time,
* date oldest Issue was opened + ability to view trend over time,
* date oldest Pull Request was opened + ability to view trend over time,
* code quality + indicator of if this has gotten better or worse,
* code churn + indicators of if that's gotten better or worse,
* test suite execution time + indicator of if that's gone up or down.
* test coverage + indicator of if that's gotten better or worse.
* callout of label with most opened issues in the last month

Anything that has an indicator of whether it's changed for better or worse would be able to be expanded to view more details &mdash; e.g. a graph or an external link (such as to Code Climate).
