Welcome to the shiny-engine wiki!

![uml](https://github.com/mleemj/shiny-engine/blob/master/demo.png)

**Design:	Abstraction of SalesStats (ie, data model) from the PGraph (ie, view model)**
* Reason:	When there is a change in the sales stats model, the graph and search strategy are not affected. (Abstraction of schema evolution from the view)
* Example:	   The number of rows in the stats is different.     
** age_group_18 = list([18, 19, 20, 21])
** age_group_22 = list([22, 23, 24])

**Design:	Abstraction of Search algorithm from the PGraph.**
* Reason:	The Graph data model is not affected by the changes in search strategy.
* Example:	SimpleSearch vs DFS search vs BFS search
