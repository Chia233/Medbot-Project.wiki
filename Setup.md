## Product Stack

Medbot Project implements the following product stack:

JS/bootstrap/handlebars > Fetch API(HTTP/JSON) > Apache/mod_wsgi > Flask > ML stack(joblib/pandas using DT/KNN) > HTTP/JSON > HTML


Note: KNN is the default algorithm returned to the front-end for display, you can un-comment and use the DT model if you wish(under doMedbot.py).

![uncomment desc](https://i.imgur.com/PLI6hhn.png)

## Environment Setup
Please refer to [this](https://medium.com/@madumalt/flask-app-deployment-in-windows-apache-server-mod-wsgi-82e1cfeeb2ed) article for more information.

You will need to be running a local copy of Apache service and change the relative file path of httpd/vhosts.conf and web.wsgi accordingly.

### Installing packages

You will need the following packages in order to run the env. I'll be using pip as the package manager in this case.

Run the following command in the console of your choice:

`pip install mod-wsgi`

`pip install pandas`

`pip install requests`

`pip install joblib`

`pip install flask`

Note: The documentation author above has made a mistake in the package name as the correct file repository can only be accessed using "mod-wsgi" (dash "-" instead of underscore "_")

### vhosts.conf

Configure vhosts.conf to use whatever local address/port as you wish. Make sure the relative file path to "web.wsgi" file is correct

![vhosts desc](https://i.imgur.com/cPbH67q.png)

### httpd.conf

Configure httpd.conf to listen to a HTTP port like 80.

![conf2 desc](https://i.imgur.com/B9BuULe.png)

Next, run the following command to get the relative file path of mod-wsgi:

`mod_wsgi-express module-config`

Note that the author has once again made a syntax mistake on calling the package (using "-" instead of "_" in "mod_wsgi-express")

Copy those lines into httpd.conf

![conf1 desc](https://i.imgur.com/weoBpIg.png)

### web.wsgi

Navigate to the root and edit web.wsgi to your relative file path like e.g "C:/Apache24/htdocs/Intel UI Project/".

![web wsgi desc](https://i.imgur.com/aD3SIGA.png) 

### Setting up the Flask environment

Once done, simply cd to the project directory using the console of your choice and run the following commands:

`set FLASK_APP=doMedbot.py`

`flask run`

Finally, access the webpage via:

`<name:port>/main`

This will serve Medbot.html under templates.

## Project Sample Images

![medbot1 sample desc](https://i.imgur.com/3LgwAPd.png)

![medbot 2 sample desc](https://i.imgur.com/osmrWSP.png)

![medbot 3 sample desc](https://i.imgur.com/sY5IDGD.png)

![medbot 4 sample desc](https://i.imgur.com/borkFV3.png)

![medbot 5 sample desc](https://i.imgur.com/7ZhoRz9.png)

## Known Bugs

There are currently no known bugs. Please report them if you encounter any.

## References/Documentation

Refer to the "Useful Links" section for resources regarding using python as a WSGI server as well as HTTP communication via JSON from JS to Python.