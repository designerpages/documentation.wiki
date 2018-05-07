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


## Flow Template + Export Template

There are two kinds of templates.  Flow Templates and Export Templates.

### Flow Templates

Flow templates control how the data of a project is iterated across.

* Default template (aptly labeled default) loops over the products in a project