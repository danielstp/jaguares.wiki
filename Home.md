Welcome to the jaguares wiki!

# Cómo instalar?

git clone https://github.com/danielstp/jaguares.git

cd jaguares

source ~/django/bin/activate

./manage.py makemigrations
./manage.py migrate
./manage.py loaddata datos
./manage.py createsuperuser
./manage.py runserver

