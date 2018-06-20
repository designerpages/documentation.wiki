# Overview

The goal of the Export Template Feature is to allow exports (pdfs now and maybe csv/xslx later) to be allow pdfs
* No need for access to dp20 repo
* Use a templating language (which we will call LiquidDP based on Liquid) to create templates
* To better understand how a template is created compare a [Final Version](http://dp-documentation.s3.amazonaws.com/export_templates/preview_original/preview.htm) to one with [LiquidDP Codes](http://dp-documentation.s3.amazonaws.com/export_templates/preview_with_notes/preview.htm)

# Getting Started with Liquid

## Two Kinds of tags

To display the value of an object use `{{ }}` for example to display the project number of a project one would do

    {{ project.project_number }}

To use a function or define an if block use `{% %}`. for example to test if project number is defined one would do

    {% if project.project_number %}
      {{ project.project_number }} is the project number of the project
    {% else %}
      there is no project number defined
    {% endif %}
    
## The importance of end
Any block that uses `{% %}` must be closed with a tag starting with end and of the same name

| tag              | is closed by        |
| -------------    |-------------        |
| if               | endif               |
| unless           | endunless           |
| for              | endfor              |
| statusrow        | endstatusrow        |
| nestedproductrow | endnestedproductrow |
| attributerow     | endattributerow     |
| roomrow          | endroomrow          |


# Liquid Resources

## Learning Liquid

* [Introduction – Liquid template language](https://shopify.github.io/liquid/basics/introduction/)
* [Liquid for Designers](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers)

## Custom DP Functionality

Some custom iterators have been created to easily loop over attributes

* [Project Statuses](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#project-statuses)
* [Nested Product](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#nested-product)
* [Attribute Row](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#attribute-row)
* [Room Row](https://github.com/designerpages/documentation/wiki/Export-Templates::Common-LiquidDP-Examples#room-row)


# Glossary

<dl>
<dt>Project</dt>
<dd>The task being done for a client/dt>
<dt>Product</dt>
<dd>A product from the Designer Pages catalog.  This includes both normal products and stubs</dt>
<dt>Project Product</dt>
<dd>The glue between the project and the product.  It is project products that are looped over in templates.  It is the project product that is assigned a status, nested products, customs attributes and other metadata</dt>
</dl>


# Flow Template + Export Template = PDF Export

There are two kinds of templates.  Flow Templates and Export Templates.

## Flow Templates

Flow templates control how the data of a project is iterated across.  Flow templates can only be edited 

* Default: (aptly labeled default) loops over the project products in a project. There are no sub groupings of content
* Rooms (ONLY COMPATIBLE WITH LIST EXPORT TEMPLATES): loops over all the rooms in a project, then lists the project product in those rooms
* Manufacturer: loops over all the manufacturers in a project, then lists the project product with that manufacturer

## Export Templates

The style of an export is dictated by the contents of the export template

### Anatomy of an Export
##### Basic Attributes
* name: name of template
* description: description of template
* family: whether the template is part of the List, Full or Simple families of templates
##### Styling Attributes
* stylesheet: There are a [set of predefined css classes already defined](https://github.com/designerpages/documentation/wiki/Export-Templates::Default-Stylesheet), but each template can have its own custom css.  These definition will ONLY apply to the current export.
* javascript: Javascript can be defined to handle complex layout, logic and styling for the template. It will will ONLY apply to the current export
##### Various Pages
* cover_page: first page of export once per export
* header: content rendered on top of over every page in export
* product_preface: content rendered before every project product
* product_body: content rendered for every project product
* product_postface: content rendered after every project product
* footer: content rendered on the bottom of of over every page in export
* final_page: last page of export
##### Settings
when a pdf is downloaded it will be in the format of

```(filename_prefix) (Name of Project) (filename_suffix) (name of template).pdf```
* filename_prefix: words before the project name in the filename
* filename_suffix: words after the project name in the filename
##### Margin
* header_margin: how much is reserved for the header
* footer_margin: how much is reserved for the footer
* left_margin: left margin
* right_margin: right margin




