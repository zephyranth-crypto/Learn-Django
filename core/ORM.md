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

# Starts-with/ Ends-with
queryset = Student.objects.filter(student_name__startswith="abc")
queryset = Student.objects.filter(student_email__endswith=".com")

queryset[0].student_id -> gives the unique id(PK)
queryset[0].department -> gives the object of the Department class

# Contains specific letters
queryset = Student.objects.filter(student_address__icontains="37-streets")

# Foreign key access
queryset = Student.objects.filter(department__deparment="Civil")
- here (__) acts as a way to access the foreign key parameters/fields

# Foreign key with special operations
queryset = Student.objects.filter(department__department__icontains = "Civil")
- here first (__) acts a way to access the foreign class fields
- second (__) however acts as a way to invoke special operatons like icontains, startswith , etc. 

- queryset.count() -> gives total no. of data in db

# Multiple field inclusion
option = ["Civil", "Electrical"] 
queryset = Student.objects.filter(department__department__in = option)

# Exclusion
queryset = Student.objects.exclude(department__department = "Civil")
- it returns all the entry other than department of civil engineering 

mmmmmm