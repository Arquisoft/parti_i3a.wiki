# Running the Participants module

Running the participants module we will offer a web service and a web application to the citizens to check that they can participate once the notification letter has been received. 

## How the service works

To check that you can participate or not, you can make a **POST** request to [this](http://participants-i3a.herokuapp.com/participants_i3a/user/) address following the next JSON format:

`{"login": email, "password": password}`

In case that the (email, password) combination are available in the database the response will be **200 OK** with the a JSON body of the form:

`{`
`"firstName": Nombre,`
`"lastName": Apellidos,`
`"age": Age 
`"ID": User ID,`
`"email": email`
`}`

In case that the (email, password) is incorrect, the response will be **404 Not found.**

You also can change your password with another **POST** request to the following [address](http://participants-i3a.herokuapp.com/participants_i3a/user/password) with the following  JSON structure:

`{"login": email, "password": password, "newPassword": newPassword}`

In case that the password is changed, the system will respond with a **200 OK**, if the user does not exist, the response will be **404 Not found**, and if the password does not match with the password introduced, the response will be **401 Unauthorized**.

## How the web-application works

Just enter into our web-application through Heroku!

[![GuestUsers Heroku](https://img.shields.io/badge/View%20on-Heroku-ff69b4.svg)](http://participants-i3a.herokuapp.com/participants_i3a/) 

You can log into the system with one of the users that are already registered in the database:
> **login**: pablo@example.com **password**: asdf

> **login**: david@example.com **password**: asdf

> **login**: freije@example.com **password**: asdf

Then you will have a graphic interface that will allow to change your password in an easy way!
