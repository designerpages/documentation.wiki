To better understand how a template is created compare a [Final Version](http://dp-documentation.s3.amazonaws.com/export_templates/preview_original/preview.htm) to one with [LiquidDP Codes](http://dp-documentation.s3.amazonaws.com/export_templates/preview_with_notes/preview.htm)

[Project Statuses](#project-statuses)

[Nested Product](#nested-product)

[Attribute Row](#attribute-row)

[Room Row](#room-row)

[Address](#address)

[Logo](#logo)

### Project Statuses

    {% if project.project_statuses %}
      {% statusrow status in project.statuses %}
        {% if status.has_both_dates %}
          <strong>{{ status.event_name }}</strong>
          <strong>{{ status.event_number}}:</strong>
    
          {{ status.event_date }}
        {% else %}          
          {% if status.date1 %}
            <strong>{{ status.event_name }}</strong>
            <strong>{{ status.event_number}}:</strong>
            {{ status.event_date }}
          {% endif %}
        {% endif %}
      {% endstatusrow %}
    {% endif %}


### Nested Product

The max attribute determines the maximum amount of nested products that will be displayed

    {% nestedproductrow nested in project_product.nested_products max:4 %}
      <div class="nes_main_cont">
        <div class="caption-full2" style="font-weight: bold;">
          {{ nested.image_caption }}
        </div>
        <div class="nested_thumb">
          {{ nested.nested_image }}
        </div>

        <div class="codeNested">
          <strong>
            {{ nested.code }}
          </strong>
        </div>

        <div class="mls" style="width: 80%; text-align: left; margin-left: 80px">
          <div class="nested_txt">
            <strong>{{ nested.name }}</strong>
          </div>
          <div class="nested_manuf_txt nested-manufacturer">
            {{ nested.brand_name }}
          </div>
        </div>

        <div class="nested_cust_spec">
          {% if nested.user_nested_qty %}
            <div class="inline-block fwb" style="font-weight: 600 !important;">
              Quantity:
            </div>
            (
            {{ nested.parent_total_qty | times: nested.user_nested_qty }}
            ({{ nested.user_nested_qty }}
            {% if nested.code %}
              per {{ nested.code }}
            {% endif %}
            x {{ nested.parent_total_qty }}
            total
            {% if nested.code %}
              {{ nested.code }}
            {% endif %}
            )
          {% endif %}
        </div>
        <div class="nested_cust_spec">
          {% attributerow nested_spec in nested.custom_attributes %}
            <div style="text-align: left">
              {% if nested_spec.is_divider %}
                {{ nested_spec.key }}
              {% else %}
                <strong>
                  {{ nested_spec.key }}:
                </strong>
                {{ nested_spec.value }}
              {% endif %}
            </div>
          {% endattributerow %}
        </div>
        <div class="nested_sells_rep">
          {% if nested.sales_rep %}
            <div class="contact-nested-name">{{ nested.sales_rep.name }}</div>
            <div class="contact-nested-info">   
              <div class="other-section-details">Email: {{ nested.sales_rep.email }}</div>
              {% if sales_rep.office_phone %}
                <div class="other-section-details">Office Phone: {{ nested.sales_rep.office_phone }}</div>
              {% endif %}
            </div>
          {% endif %}
        </div>
      </div>
    {% endnestedproductrow %}


### Attribute Row

Separator dictates what character(s) will be displayed between attributes

    {% if project_product.custom_attributes %}
      {% attributerow item in project_product.custom_attributes seperator:"&nbsp;&nbsp;-&nbsp;&nbsp;" %}
        <div>
          {% if custom_specification.is_divider %}
            <span class="divider">{{ item.key }}</span>
          {% else %}
            <strong>{{ item.key }}:</strong>
          {% endif %}
          
          {{ item.value }}
        </div>
      {% endattributerow %}
    {% endif %}

### Room Row

    {% if project_product.rooms %}
      {% roomrow room in project_product.rooms %}
        <div>
          <div class="roomf5"><strong>{{ room.number }} </strong></div>
          <div class="rooml5"><strong>{{ room.value }} </strong></div>
          <div class="roomr">
            {% if room.units %}
              <strong>
                {{ room.units }}
              </strong>
            {% endif %}
            <br>
          </div>
        </div>
      {% endroomrow %}
    {% endif %}

### Address
    {% if project.show_address && project.office %}
      {{ project.office_full_address }}
    {% endif %}

### Logo
    {% if project.office_logo %}
      {{ project.office_logo }}
    {% else %} 
      {{ firm_logo }}
    {% endif %}