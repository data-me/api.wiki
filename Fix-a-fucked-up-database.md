## Run the commands below to get your database shine like new again

`DROP DATABASE datame;`

`CREATE DATABASE datame;`

`python mysite/manage.py migrate datame`

`python mysite/manage.py migrate createsuperuser`

Keep in mind that your "datameuser" is kept and is not required to fix it.