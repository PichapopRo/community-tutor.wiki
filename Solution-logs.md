## How to set a query param in Django using a drop-down select
- **Date:** 14:45 26/11/2024
### Solution
In a GET form, simply set the name of the element such as input to be the query parameter name. 
```XML
<form method="GET" action="{% url 'session-list' %}">
     <select name="YOUR PARAM NAME" id='ID'>
          <option value="">All</option>
          {% for category in categories %}
              <option value="{{ YOUR PARAM VALUE }}" id="ID">TEXT</option>
          {% endfor %}
      </select>
      <input type="submit" value="Filter">
</form>
```
The Result: 
```
your_url/?YOUR PARAM NAME=YOUR PARAM VALUE
```
### Resources
- https://youtu.be/0x0pWrm2nKI