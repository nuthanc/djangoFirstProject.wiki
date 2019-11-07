Welcome to the djangoFirstProject wiki!

* django-admin startproject ProTwo and cd into it.
* python manage.py startapp AppTwo or django-admin startapp AppTwo
* Modify settings.py of ProTwo to include AppTwo as well as add template and static path constants with the help of os.path.join(BASE_DIR,"templates") and os.path.join(BASE_DIR,"static") and create those directories in the main project folder. Also add those constants in the right places in the settings.py file.
* Add include path for urls.py of AppTwo.
* Create functions in views.py file for the appropriate urls to display.
* In the templates directory create a App specific index.html and display the template there.
* For creating models, go the models.py of the application and create a Class which inherits models.Model. The attributes in this class are equivalent to Column names.
* python manage.py migrate, python manage.py makemigrations AppTwo, python manage.py migrate
* Register with admin and run python manage.py createsuperuser

* For django forms, checkout this link: https://github.com/nuthanc/basicforms
