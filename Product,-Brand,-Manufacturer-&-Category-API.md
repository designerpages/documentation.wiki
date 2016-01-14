The following api's power things such as Showrooms, interior design, Neocon and the facebook page. When no format is specified json is returned

### List of Types

* [Brands](#brands)
* [Category](#category)
* [Product](#product)
* [Updates](#updates)

### DesignerPages Endpoints
All of the endpoints below are powered by the designerpages application.  as such all endpoints should be prefaced by https://www.designerpages.com

Endpoints are either classified (namespaced) as v1 or v2. If viewing a resource that can be paginated like [https://www.designerpages.com/api/v2/categories/42/products](https://www.designerpages.com/api/v2/categories/42/products) a view state object will exist in the response similar to

    view_state: {
      current_page: 1,
      per_page: 50,
      total_pages: 2,
      total_entries: 73
    }

All v2 endpoints will accept the per_page and page query parameter.  The default value of per_page is always 50 and the default page is always 1.  To hit the latest version of an endpoint just visit the url without v1 or v2 in the url. for example [https://www.designerpages.com/api/categories/412/products](https://www.designerpages.com/api/categories/412/products) will return 
[https://www.designerpages.com/api/v2/categories/412/products](https://www.designerpages.com/api/v2/categories/412/products) rather than
 [https://www.designerpages.com/api/v1/categories/412/products](https://www.designerpages.com/api/v1/categories/412/products).  As a rule when endpoints are deprecated they will be moved into a version of the api rather than dropped entirely in order to provide the best support possible.

Whether one wants to use v1 or v2 of an endpoint depends entirely upon the needs and whims of the developer


####<a name="brands"></a>Brands Info
* [/brands/:id](https://www.designerpages.com/brands/78)
  * version: N/A
  * full path: N/A
  * purpose: used to power the frontend of designerpages.com. accepts filters to filter products
  * controller#action: categories#show
  * parameters
    * query: string value to filter within results
    * [dpc[any][]](https://www.designerpages.com/brands/78/?m[any][]=122): filter results by category id 
* [/api/brands.json](https://www.designerpages.com/api/brands.json?term=ralph)
  * version: 1
  * full path: /api/v1/brands.json
  * note: when no term is passed, will return a list of **ALL** brands.  uri was once /brands.json or /manufacturers.js?jsoncallback=blargh, a redirect keeps the old uri working. Also json format always works, and that format does not require a callback.
  * purpose: list **ALL** brands, and with params matching a certain term
  * controller#action: brands#index_api
  * parameters
    + jsoncallback (only required for js format) - you know....jsonp stuf. example: jQuery15105095709620509297_1357208700691
    * term - an optional string to search for in the manufacturer. all results will start with term name. ex: &term=ralph
* [/api/brands/:id](https://www.designerpages.com/api/brands/78)
  * version: 1
  * full path: /api/v1/brands/78
  * note: a seperate api existed at brands.designerpage.com powered by mongo. the data within that system has been merged into this system.  to preserve functionality either a brands, say in this example B&B Italia Furniture, it's database id ([9](https://www.designerpages.com/api/brands/9)), param ([b-b-italia](https://www.designerpages.com/api/brands/b-b-italia)) or mongo id ([4e8ae61d81f74c4e5700000a](https://www.designerpages.com/api/brands/4e8ae61d81f74c4e5700000a)) can be used to access the record
  * purpose: returned detailed info of a single brand
  * controller#action: brands#index_api
  * parameters
* [/api/brands/:brand_id/products](https://www.designerpages.com/api/brands/78/products?order=name&normalize=true&page=1&per_page=10&_=1357208711662&term=wash)
  * version: 1
  * full path: /api/v1/brands/:brand_id/products
  * note: uri was once /api/manufacturers/:manufacturer_id/products, a redirect keeps the old uri working
  * purpose: list all products belonging to a manufacturer
  * controller#action: products#brands_products_api
  * parameters
    + normalize (required) -  not sure what it does but if it is not set to true a 500 error is raised. only value: true, ergo ?normalize=true
    * term - a string to search for in the products. ex: &term=wash
    * order - column to order the results by. ex: &order=name
    * page - allows pagination through results. ex: &page=1
    * per_page - sets number of results to be returned. ex: &per_page=10
    * _: - not used by the api itself, but passing in a random value, prevents caching of results. ex: &_=1357208711662)
  * note: again if normalize=true is passed in a 500 error will be raised
* [/api/brands/search_by_name](https://www.designerpages.com/api/brands/search_by_name)
  * version: 1
  * full path: /api/v1/brands/search_by_name
  * note: when no term is passed, will return a list of **first 30** brands. the difference between this and /api/brands is that this will return a max of 30 brands.  It is suggested that one use this method for things like autocomplete
  * purpose: list first **30** brands that match a certain term.
  * controller#action: brands#search_by_name
  * parameters
    * term - an *optional* string to search for in the manufacturer. all results will start with term name. ex: &term=ralph
* [/api/brands/:brand_id/products](https://www.designerpages.com/api/brands/412/products)
  * partner endpoint: /api/partner/:api_key/brands/:id/products
  * version: 1
  * full path: /api/brands/:id/products
  * purpose: list the 10 most recently updated products belonging to a category
  * controller#action: products#brands_products_api
  * parameters
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied
    * specs: when ANY value is supplied, product specifications are included. [example](https://www.designerpages.com/api/v2/brands/105162/products?specs=1&product_ids[]=4563961)
    * product_ids: only retrieves selected product_ids. [example](https://www.designerpages.com/api/v2/brands/105162/products?specs=1&product_ids[]=4563961)
* [/api/v2/brands/:brand_id/products](https://www.designerpages.com/api/brands/412/products)
  * partner endpoint: /api/partner/:api_key/brands/:id/products
  * version: 2
  * full path: /api/v2/brands/:id/products
  * purpose: list the 10 most recently updated products belonging to a category
  * controller#action: api/v2/brands#products
  * parameters
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied

####<a name="category"></a>Category Info
* [/categories/:id](https://www.designerpages.com/categories/492)
  * version: N/A
  * full path: N/A
  * purpose: used to power the frontend of designerpages.com. accepts filters to filter products
  * controller#action: categories#show
  * parameters
    * query: string value to filter within results
    * [m[any][]](https://www.designerpages.com/categories/carpet/?m[any][]=1829): filter results by manufacturer_id 
* [/api/categories](https://www.designerpages.com/api/categories)
  * partner endpoint: /api/partner/:api_key/categories
  * version: 1
  * full path: /api/v1/categories
  * purpose: return a list of all categories
  * controller#action: categories#index_api
  * parameters
    * none
* [/api/categories/:id](https://www.designerpages.com/api/categories/492)
  * partner endpoint: /api/partner/:api_key/categories/:id
  * version: 2
  * full path: /api/v2/categories/:id
  * purpose: return detailed info of a single categories
  * note: there is no v1 version of this endpoint
  * controller#action: api/v2/categories#show
  * parameters
    * none
* [/api/categories/:category_id/products](https://www.designerpages.com/api/categories/412/products)
  * partner endpoint: /api/partner/:api_key/categories/:id/products
  * version: 2
  * full path: /api/v2/categories/:id/products
  * purpose: list the 10 most recently updated products belonging to a category
  * controller#action: api/v2/categories#products
  * parameters
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied
* [/api/v1/categories/:category_id/products](https://www.designerpages.com/api/categories/412/products)
  * version: 1
  * full path: /api/v1/categories/:id/products
  * purpose: list the 10 most recently updated products belonging to a category
  * controller#action: categories#products_api
  * parameters
    * none    


####<a name="product"></a>Product Info
* [/search/products?query=string](https://www.designerpages.com/search/products?query=chair)
  * version: N/A
  * full path: N/A
  * purpose: used to power the frontend of designerpages.com. accepts filters to filter products
  * controller#action: categories#show
  * parameters
    * query (required): string value to search
    * [m[any][]](https://www.designerpages.com/search/products?query=chair&m%5Bany%5D%5B%5D=1429): filter results by manufacturer_id 
    * [dpc[any][]](https://www.designerpages.com/search/products?query=chair&dpc%5Bany%5D%5B%5D=1292): filter results by category id 
* [/api/products](https://www.designerpages.com/api/products?product_ids[]=701041&product_ids[]=31680)
  * purpose: return a detailed list of specified products
  * controller#action: products#brands_products_api
  * parameters
    * product_ids (required): an array of product ids. ex: ?product_ids[]=701041&product_ids[]=31680
* [/api/products/:id](https://www.designerpages.com/api/products/13453)
  * purpose: return a detailed list of a single product
  * controller#action: products#show
  * parameters
    * id (required): unique integer value of products, ex: api/products/13453
    * specs: include mapping of specification foreign keys to their names, ex [/products/1463262.json?specs=1](https://www.designerpages.com/products/1463262.json?specs=1)
* [/api/v2/products](https://www.designerpages.com/api/v2/products?brand_id=78&dpc_id=262&page=2&per_page=75)
  * partner endpoint: /api/v2/products
  * version: 2
  * full path: /api/v2/products
  * purpose: list all products that match the parameters
  * controller#action: api/v2/products#index
  * parameters
    * brand_id: id(s) of brand/manufacturer that should be matched. can either be a scalar or an array (ex: brand_id=6 or brand[]=6&brand_id[]=8 both work)
    * manufacturer_id: id(s) of brand/manufacturer that should be matched.  EXACT SAME AS BRAND_ID PARAMETER can either be a scalar or an array (ex: manufacturer_id=6 or manufacturer_id[]=6&manufacturer_id[]=8 both work)
    * dpc_id: id(s) of dp_category that should be matched.  can either be a scalar or an array (ex: dpc_id=6 or dpc_id[]=6 both work)
    * product_ids: ids of products that should be retrieved. [example](https://www.designerpages.com/api/v2/categories/1042/products?specs=1&product_ids[]=4563961)
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied
    * specs: when ANY value is supplied, product specifications are included. [example](https://www.designerpages.com/api/v2/categories/1042/products?specs=1&product_ids[]=4563961)

####<a name="updates"></a>Updates

* [/api/updates/products](https://www.designerpages.com/api/v2/updates/products?datetime=1397510821)
  * partner endpoint: /api/partner/:api_key/updates/products
  * version: 2
  * full path: /api/v2/updates/products  
  * purpose: list all products added since datetime
  * controller#action: api/v2/updates#products
  * parameters
    * datetime (required): date/time in unix format (seconds since unix epoch)
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied
    * specs: when ANY value is supplied, product specifications are included. [example](https://www.designerpages.com/api/v2/brands/105162/products?specs=1&product_ids[]=4563961)
    * product_ids: only retrieves selected product_ids. [example](https://www.designerpages.com/api/v2/products?datetime=0&specs=1&product_ids[]=4563961)
* [/api/updates/brands](https://www.designerpages.com/api/v2/products?datetime=0&specs=1&product_ids[]=4563961)
  * partner endpoint: /api/partner/:api_key/brands/products
  * version: 2
  * full path: /api/v2/updates/brands  
  * purpose: list all products added since datetime
  * controller#action: api/v2/updates#brands
  * parameters
    * datetime (required): date/time in unix format (seconds since unix epoch)
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied
* [/api/updates/specifications](https://www.designerpages.com/api/v2/updates/specifications?datetime=1397510821)
  * partner endpoint: /api/partner/:api_key/specifications/products
  * version: 2
  * full path: /api/v2/updates/specifications  
  * purpose: list all products added since datetime
  * controller#action: api/v2/updates#specifications
  * parameters
    * datetime (required): date/time in unix format (seconds since unix epoch)
    * per page: defaults to 50 when not supplied
    * page: defaults to 1 when not supplied



####Notes:
* Lunchbox uses the v2 products endpoint with a specific set of params [/api/v2/products?brand_id%5B%5D=95&page=1&active=1](https://www.designerpages.com/api/v2/products?brand_id%5B%5D=95&page=1&active=1) the important parameter here is ?active=1