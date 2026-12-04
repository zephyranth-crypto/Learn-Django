# Ordering in Django 
- Receipe.objects.all().order_by("receipe_views_count")
- Negative sign(-) reverse the order
- [0:2] : used for slicing i.e. only return the 1st and 2 nd elements 

# Filtering
- Receipe.objects.filter(receipe_view_count = 100)
- Receipe.objects.filter(receipe_view_count__lte = 100) : less than or equals to 100
- Receipe.objects.filter(receipe_view_count__gte = 100) : Greater than or equals to 100 

# Random Number Initialization 
```python
import random
vege.receipe_view_count = random.randint(10, 100)
```