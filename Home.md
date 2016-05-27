Welcome to the CMAD-blog-2 wiki!

User Creation
***

localhost:8080/CMAD-blog-2/rest/user


Ensure admin is created this will help in data entry
{
    "userId": "admin",
    "password": "password",
    "userName": "Admin Baba",
    "email": "admin@absot.com"
}

{
    "userId": "vishalh",
    "password": "password",
    "userName": "Vishal Hanna",
    "email": "vishalh@absot.com"
}

{
    "userId": "moonmoon",
    "password": "password",
    "userName": "MoonMoon Sen",
    "email": "moonmoon@absot.com"
}

=====================================

login will be valid for 1 hr 

localhost:8080/CMAD-blog-2/rest/authentication

POST /CMAD-blog-2/rest/authentication HTTP/1.1
Host: localhost:8080
Cache-Control: no-cache
Postman-Token: 8f52860b-f9d1-3fdd-9315-047f63086150
Content-Type: application/x-www-form-urlencoded

username=admin&password=password

POST
localhost:8080/CMAD-blog-2/rest/authentication?username=moonmoon&password=password

will return token use it for any future purpose
