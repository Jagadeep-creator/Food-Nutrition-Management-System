
# CRUD-Food-Nutrition-Management-System

## Exercise: Django MVT – CRUD Operations
## DATE: 23-10-26
**Title:** Food Nutrition Management System

**Aim:** To develop a simple Food Nutrition Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage food and beverage nutritional details. The application should allow users to add, view, update, and delete food records.

## Model Details:

Create a `FoodItem` model with the following fields:

1. `food_name` – CharField
2. `food_type` – CharField (Veg/Non-Veg)
3. `protein` – DecimalField (per 100 grams)
4. `carbs` – DecimalField (per 100 grams)
5. `total_sugars` – DecimalField (per 100 grams)
6. `consumability` – CharField
7. `reference_quantity` – CharField

## Initial Food Records:

1. Coca-Cola
2. Amul Taaza Milk
3. Epigamia Protein Shake
4. Monster Ultra White
5. Sugarcane Juice (1 Litre)

## Tasks to Perform:

1. Create a Django project and an application.
2. Define the `FoodItem` model and perform database migrations.
3. Implement the Create operation to add new food nutritional details.
4. Implement the Read operation to display all food records.
5. Implement the Update operation to modify food details and nutritional values.
6. Implement the Delete operation to remove a food record.
7. Configure URL routing and create the required HTML templates.
8. Display food type, protein, carbohydrates, total sugars, and consumability status.
9. Add Edit and Delete actions for each food record.
10. Test all CRUD operations in the browser.

## Program : 
```
add.html: 
<!DOCTYPE html>
<html>
<head>
    <title>Add Food</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f1f8f3;
            padding: 40px;
        }

        h1 {
            text-align: center;
            color: #176b3a;
        }

        form {
            background-color: white;
            max-width: 450px;
            margin: 30px auto;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 3px 12px #cccccc;
        }

        label {
            font-weight: bold;
            color: #176b3a;
        }

        input, select {
            width: 100%;
            padding: 11px;
            margin-top: 8px;
            margin-bottom: 20px;
            border: 1px solid #cccccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            background-color: #198754;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #126b40;
        }

        a {
            display: block;
            text-align: center;
            color: #176b3a;
            text-decoration: none;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h1>Add New Food Item</h1>

    <form method="POST">
        {% csrf_token %}

        <label>Food Name</label>
        <input type="text" name="food_name" required>

        <label>Food Type</label>
        <select name="food_type">
            <option value="Veg">Veg</option>
            <option value="Non-Veg">Non-Veg</option>
            <option value="Unknown">Unknown</option>
        </select>

        <label>Protein (per 100g)</label>
        <input type="number" step="0.01" name="protein" required>

        <label>Carbs (per 100g)</label>
        <input type="number" step="0.01" name="carbs" required>

        <label>Total Sugars (per 100g)</label>
        <input type="number" step="0.01" name="total_sugars" required>

        <label>Consumability</label>
        <input type="text" name="consumability" required>

        <button type="submit">Add Food</button>

        <a href="/">Back to Home</a>

    </form>

</body>
</html>
home.html : 
<!DOCTYPE html>
<html>
<head>
    <title>Food Nutrition Management</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f1f8f3;
            margin: 0;
            padding: 40px;
        }

        h1 {
            text-align: center;
            color: #176b3a;
            margin-bottom: 30px;
        }

        .container {
            max-width: 1200px;
            margin: auto;
        }

        .add-btn {
            display: inline-block;
            background-color: #198754;
            color: white;
            padding: 12px 20px;
            text-decoration: none;
            border-radius: 6px;
            margin-bottom: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: white;
            box-shadow: 0 3px 10px #cccccc;
        }

        th {
            background-color: #176b3a;
            color: white;
            padding: 15px;
        }

        td {
            padding: 13px;
            text-align: center;
            border-bottom: 1px solid #dddddd;
        }

        tr:hover {
            background-color: #eaf5ed;
        }

        .edit-btn {
            background-color: #ffc107;
            color: black;
            padding: 7px 12px;
            text-decoration: none;
            border-radius: 5px;
        }

        .delete-btn {
            background-color: #dc3545;
            color: white;
            padding: 7px 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        form {
            display: inline;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>Food Nutrition Management System</h1>

    <a href="/add/" class="add-btn">+ Add New Food</a>

    <table>
        <tr>
            <th>Food Name</th>
            <th>Food Type</th>
            <th>Protein (g)</th>
            <th>Carbs (g)</th>
            <th>Total Sugars (g)</th>
            <th>Consumability</th>
            <th>Action</th>
        </tr>

        {% for food in foods %}
        <tr>
            <td>{{ food.food_name }}</td>
            <td>{{ food.food_type }}</td>
            <td>{{ food.protein }}</td>
            <td>{{ food.carbs }}</td>
            <td>{{ food.total_sugars }}</td>
            <td>{{ food.consumability }}</td>

            <td>
                <a href="/update/{{ food.id }}/" class="edit-btn">Edit</a>

                <form action="/delete/{{ food.id }}/" method="POST">
                    {% csrf_token %}
                    <button type="submit" class="delete-btn">Delete</button>
                </form>
            </td>
        </tr>
        {% endfor %}

    </table>

</div>

</body>
</html>
update.html : 
<!DOCTYPE html>
<html>
<head>
    <title>Update Food</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f1f8f3;
            padding: 40px;
        }

        h1 {
            text-align: center;
            color: #176b3a;
        }

        form {
            background-color: white;
            max-width: 450px;
            margin: 30px auto;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 3px 12px #cccccc;
        }

        label {
            font-weight: bold;
            color: #176b3a;
        }

        input, select {
            width: 100%;
            padding: 11px;
            margin-top: 8px;
            margin-bottom: 20px;
            border: 1px solid #cccccc;
            border-radius: 5px;
            box-sizing: border-box;
        }

        button {
            width: 100%;
            padding: 12px;
            background-color: #198754;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-size: 16px;
        }

        button:hover {
            background-color: #126b40;
        }

        a {
            display: block;
            text-align: center;
            color: #176b3a;
            text-decoration: none;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <h1>Update Food Details</h1>

    <form method="POST">
        {% csrf_token %}

        <label>Food Name</label>
        <input type="text" name="food_name"
        value="{{ food.food_name }}" required>

        <label>Food Type</label>
        <select name="food_type">
            <option value="Veg" {% if food.food_type == "Veg" %}selected{% endif %}>Veg</option>
            <option value="Non-Veg" {% if food.food_type == "Non-Veg" %}selected{% endif %}>Non-Veg</option>
            <option value="Unknown" {% if food.food_type == "Unknown" %}selected{% endif %}>Unknown</option>
        </select>

        <label>Protein (per 100g)</label>
        <input type="number" step="0.01" name="protein"
        value="{{ food.protein }}" required>

        <label>Carbs (per 100g)</label>
        <input type="number" step="0.01" name="carbs"
        value="{{ food.carbs }}" required>

        <label>Total Sugars (per 100g)</label>
        <input type="number" step="0.01" name="total_sugars"
        value="{{ food.total_sugars }}" required>

        <label>Consumability</label>
        <input type="text" name="consumability"
        value="{{ food.consumability }}" required>

        <button type="submit">Update Food</button>

        <a href="/">Back to Home</a>

    </form>

</body>
</html>
models.py: 
from django.db import models

class FoodItem(models.Model):

    food_name = models.CharField(max_length=100)

    food_type = models.CharField(max_length=20)

    protein = models.DecimalField(max_digits=6, decimal_places=2)

    carbs = models.DecimalField(max_digits=6, decimal_places=2)

    total_sugars = models.DecimalField(max_digits=6, decimal_places=2)

    consumability = models.CharField(max_length=50)

    def __str__(self):
        return self.food_name
urls.py: 
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
    path('add/', views.add_food, name='add_food'),
    path('update/<int:id>/', views.update_food, name='update_food'),
    path('delete/<int:id>/', views.delete_food, name='delete_food'),
views.py : 
from django.shortcuts import render, redirect, get_object_or_404
from .models import FoodItem


# READ - Display all food items
def home(request):
    foods = FoodItem.objects.all()
    return render(request, 'home.html', {'foods': foods})


# CREATE - Add a new food item
def add_food(request):

    if request.method == 'POST':

        food_name = request.POST['food_name']
        food_type = request.POST['food_type']
        protein = request.POST['protein']
        carbs = request.POST['carbs']
        total_sugars = request.POST['total_sugars']
        consumability = request.POST['consumability']

        FoodItem.objects.create(
            food_name=food_name,
            food_type=food_type,
            protein=protein,
            carbs=carbs,
            total_sugars=total_sugars,
            consumability=consumability
        )

        return redirect('/')

    return render(request, 'add.html')


# UPDATE - Edit food details
def update_food(request, id):

    food = get_object_or_404(FoodItem, id=id)

    if request.method == 'POST':

        food.food_name = request.POST['food_name']
        food.food_type = request.POST['food_type']
        food.protein = request.POST['protein']
        food.carbs = request.POST['carbs']
        food.total_sugars = request.POST['total_sugars']
        food.consumability = request.POST['consumability']

        food.save()

        return redirect('/')

    return render(request, 'update.html', {'food': food})


# DELETE - Remove a food item
def delete_food(request, id):

    food = get_object_or_404(FoodItem, id=id)

    if request.method == 'POST':
        food.delete()

    return redirect('/')

style.css: 
.container {
    max-width: 1200px;
    margin: auto;
}

h1 {
    color: #176b3a;
    text-align: center;
    margin-bottom: 30px;
    font-size: 32px;
}

.add-btn {
    display: inline-block;
    background-color: #198754;
    color: white;
    padding: 12px 20px;
    text-decoration: none;
    border-radius: 6px;
    margin-bottom: 20px;
    font-weight: bold;
}

.add-btn:hover {
    background-color: #126b40;
}

table {
    width: 100%;
    border-collapse: collapse;
    background-color: white;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
    border-radius: 10px;
    overflow: hidden;
}

th {
    background-color: #176b3a;
    color: white;
    padding: 16px;
    text-align: center;
}

td {
    padding: 14px;
    text-align: center;
    border-bottom: 1px solid #e5eee7;
}

tr:hover {
    background-color: #f0f8f2;
}

.edit-btn {
    background-color: #ffc107;
    color: #222;
    padding: 7px 12px;
    text-decoration: none;
    border-radius: 5px;
    display: inline-block;
    margin: 3px;
}

.delete-btn {
    background-color: #dc3545;
    color: white;
    padding: 7px 12px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    margin: 3px;
}

button:hover {
    opacity: 0.85;
}

form {
    background-color: white;
    max-width: 550px;
    margin: 30px auto;
    padding: 30px;
    border-radius: 10px;
    box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

input, select {
    width: 100%;
    padding: 11px;
    margin-top: 8px;
    margin-bottom: 18px;
    border: 1px solid #ccd8ce;
    border-radius: 5px;
}

input:focus, select:focus {
    outline: 2px solid #198754;
}

button {
    background-color: #198754;
    color: white;
    padding: 12px 20px;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-weight: bold;
}

.back-btn {
    display: block;
    text-align: center;
    color: #176b3a;
    margin-top: 20px;
    text-decoration: none;
}
ulrs . py of myproject: 
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('products.urls')),
```

## Expected Result:

A working Django MVT application that performs Create, Read, Update, and Delete operations on food records using Django ORM. The application should display nutritional information, food categories, and consumability status in an organized table format.
## Output:
<img width="1917" height="1040" alt="image" src="https://github.com/user-attachments/assets/f7406ae1-b898-4adb-98ac-1357dd6c0dad" />

