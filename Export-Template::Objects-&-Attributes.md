## Top Level objects

`{{ project }}` and `{{ project_product }}` can be used through the template.  Project and ProjectProduct are not sub objects

### Project
* logo - logo of the project
* export\_name - name of export as supplied by user
* export\_name\_length - length of string of "export_name"
* notes - user supplied notes
* city\_state - city and state of project ex: `New York, New York`
* project\_number - project 
* office\_logo - logo of office (this is empty for most offices/firms)
* show\_address - returns true if the address should be displayed for a project. it is a helper function for if blocks 

```
{% if project.show\_address %}
  {{ project.address\_single\_line }}
{% endif %}
``` 
* office\_full\_address - address of the office on a single line ex: `225 W35th, Suite 1100, New York, New York 10001`  
* statuses - array of ProjectStatus[Drop] objects. can be used with [status row iterator](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#project-statuses).  Each instance will be a [ProjectStatus](https://github.com/designerpages/documentation/wiki/Export-Template::Objects-&-Attributes#projectstatus)
* status\_dates - lists dates with pipe as seperator ex: `6/23/18 | 6/29/18` or `7/19/18` 

### ProjectProduct

Certain values and their labels can be displayed in red when the user designates it as so.  All label functions (ie those ending in label) will be turned red.  It is for this reason that one should use the description_label function rather than type description in the template

* brand\_name\_label - label for brand name project product.  Will be printed red automatically if the project product requires it.  is defined in the template. default: Manufacturer
* brand\_name - brand name of project product.  Will be printed red automatically if the project product requires it.
* name\_label - label for the name of the project product.  Will be printed red automatically if the project product requires it.  is defined in the template. default: Style/Series:
* name - name of the project product.  Will be printed red automatically if the project product requires it.
* dp\_category\_name - name of category selected by user
* code\_label - label for the code of the project product.  Will be printed red automatically if the project product requires it.  is defined in the template. default: Code:
* code - code of project product.  Will be printed red automatically if the project product requires it.
* description\_label - label for description of project product.  Will be printed red automatically if the project product requires it.
* description - description of the project product.  Will be printed red automatically if the project product requires it.
* notes\_label - label for notes of project product.  Will be printed red automatically if the project product requires it.
* notes - notes of the project product.   Will be printed red automatically if the project product requires it.
* general\_notes - general notes
* is\_nested - returns true if project product is nested.
* is\_nested? - alias for is_nested
* cost\_unit - cost per unit of project product
* product\_total - total nested products
* rooms - returns array of rooms of project product.  can be iterated using the room_row function, and each instance would be a room
* dp\_brand\_link - url of the brand page on designerpages ex: [https://www.designerpages.com/brands/certainteed](https://www.designerpages.com/brands/certainteed/?)
* custom\_specification\_names - names of all custom attributes seperated by | ex:  Red | Large | Symetrical
* sub\_folder\_names - names of all sub folders seperated by ,
* tag\_names - alias of sub\_folder\_names
* custom\_attributes - array of CustomAttribute[Drop] objects. can be used with [status row iterator](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#project-statuses).  Each instance will be a [ProjectStatus](https://github.com/designerpages/documentation/wiki/Export-Template::Objects-&-Attributes#projectstatus)

* descendants\_info
* sales\_rep
* sales\_rep\_name
* dealer\_name
* has\_approvals
* nested\_products
* nested\_image
* image\_detail\_1
* image\_detail\_2
* image\_detail(num)
* image\_caption
* image

### ProjectProductRoom
* number
* value
* units

### ProjectStatus
* has\_both\_dates
* event\_number
* event\_date

### SalesRep
* name
* email\_label
* email
* office\_phone\_label
* office\_phone
* mobile\_phone\_label
* mobile\_phone

### TableRowLoop
* index
* index0
* col0
* rindex
* rindex0
* first
* last
* col\_first
* col\_last
* increment!

### CustomSpecificationDrop
* key
* value

<!-- 
### Office Drop Attributes
* address\_single\_line - all values on a single line example: `225 W35th, Suite 1100, New York, New York 10001`  
* address\_multi\_line - all values with address line 1, address line 2, and city state zip all on the same line

```
225 W35th, Suite 1100
New York, New York 10001
```

### Product
* name - 
-->