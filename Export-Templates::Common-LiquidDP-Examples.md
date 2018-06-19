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


### Nested Product Snippet

    {% if project_product.nested_products %}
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
      {% endnestedproductrow %}
    {% endif %}


### Attribute Row Snippet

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

### Room Row Snippet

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