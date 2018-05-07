## Overview

The goal of the Export Template Feature is to allow exports (pdfs now and maybe csv/xslx later) to be allow pdfs
* No need for access to dp20 repo
* Use a templating language (which we will call LiquidDP based on Liquid) to create templates

## Glossary

<dl>
<dt>Project</dt>
<dd>***Need Copy****</dt>
<dt>Product</dt>
<dd>A product from the Designer Pages catalog.  This includes both normal products and stubs</dt>
<dt>Project Product</dt>
<dd>The glue between the project and the product.  It is project products that are looped over in templates.  It is the project product that is assigned a status, nested products, customs attributes and other metadata</dt>
</dl>


## Flow Template + Export Template = PDF Export

There are two kinds of templates.  Flow Templates and Export Templates.

### Flow Templates

Flow templates control how the data of a project is iterated across.  Flow templates can only be edited 

* Default: (aptly labeled default) loops over the project products in a project. There are no sub groupings of content
* Rooms (ONLY COMPATIBLE WITH LIST EXPORT TEMPLATES): loops over all the rooms in a project, then lists the project product in those rooms
* Manufacturer: loops over all the manufacturers in a project, then lists the project product with that manufacturer

### Export Templates

