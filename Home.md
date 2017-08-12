# Brainstorming

* Backend tool options
  * Sinatra
    * Pros: Small.
    * Cons: No integrated templating or models.
  * Rails
    * Pros: Easy to find developers for, MVC all in one package.
    * Cons: Complexity.
* Frontend tool options
  * [Highcharts](http://www.highcharts.com/) &mdash; free for non-profit projects
  * [jQuery](https://jquery.com/)
  * [Handlebars](http://handlebarsjs.com/)
  * [React](https://facebook.github.io/react/), possibly?

General design things to consider:

1. Provide everything via JSON APIs, pull everything together in the frontend?
  * Pros: maybe easier bc that's what all the frontend frameworks seem to assume
  * Cons: bad for SEO, difficulty making URLs work properly. (e.g., if you use HTML Push State to add /blah, you need directly going to /blah to wind up in the same state)
2. Make it a proper service with a way to manage repositories? (as opposed to just specifying repositories in some configuration somewhere, and redeploying to add/remove them)
  * Pros:
    * allow other projects to use it,
    * possible source of income for Ruby Together?
  * Cons:
    * considerable added complexity &mdash; maybe? may not be true if we want the ability to add/edit projects without re-deploying.

## Glanceable Information

Dashboards are for glanceable information. They alert you that something is wrong and allow you to, at a glance, check whether something is or is not wrong.

A good approach for this kind of interface is "overview, select, dive deep." In other words, provide glanceable information at the top level, and allow a way to request more information.

As an example, we could have the top level of the site contain a small amount of high-level information about each repository, so you can quickly find areas of interest. Then, you can have a repository-level overview &mdash; basically a superset of what how_is provides. Once in that view, you could have an option to view details for part of an overview, such as trends of a section over time.

Related: http://www.infovis-wiki.net/index.php/Focus-plus-Context

## Dashboard Contents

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

Some of this information would be pulled [from Code Climate](https://codeclimate.com/github/rubygems/rubygems).

## Data Lifetimes

**NOTE:** These are just preliminary numbers that are hopefully generous enough to accommodate anything we want to do. The final numbers may be different.

| Report precision | Timeframe this precision should be supported |
|------------------|----------------------------------------------|
| Yearly           | forever                                      |
| Monthly          | last 3 years                                 |
| Weekly           | last 6 months                                |
| Daily            | last 3 months                                |
