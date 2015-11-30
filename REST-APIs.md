## 1. Authentication

## 1.1 Register

Method: Post

URL: <https://api.algohub.org/register>

Curl example:

    curl -i -H "Content-Type: application/json" -X POST -d '{"username":"soulmachine","password":"soul123","email":"soulmachine@gmail.com","gender":"Male","occupation":"Professional","captcha":{"vendor":"recaptcha","response":"xxx","remoteip":"172.18.80.193"}}' http://api.algohub.org/register


## 1.2 Login

Method: POST

URL: <https://api.algohub.org/login>

Curl example:

    curl -i -H "Content-Type: application/json" -X POST -d '{"username":"admin","password":"admin"}' http://api.algohub.org/login

## 1.3 Signout

Method: Get

URL: <https://api.algohub.org/signout>

Curl example:

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZWYiLCJleHAiOjE0NDkwMzk1NjQsInBhcyI6ImNkZ0dvd2lTIn0.r3T4MCFaJ3kQXWDh92PpaaqZE55UtIRCqhiRH9UCfNK9t2AsHmcsPKLPsNcHof5CjzQC8EFg7bmKh6Bwu_gPsg" -X GET http://api.algohub.org/signout

## 1.4 Reset password

Method: Post

URL: <https://api.algohub.org/password/reset>

Curl example:

    curl -i -H "Content-Type: application/json" -X POST -d '{"username":"soulmachine","captcha":{"vendor":"recaptcha","response":"xxx","remoteip":"172.18.80.193"}}' http://api.algohub.org/password/reset


# 1.5 Change password

Method: Post

URL: <https://api.algohub.org/password/change>

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZSIsImV4cCI6MTQ0OTA0MTg0NSwicGFzIjoiN25KSjZ6Z1MifQ.2F7Sv_zfOoH-msWTmkrNN58jgBxtAfhwUC-ABZsBTc15SqYtAJgaVWYRaWLW8ofamvKCSymsj1ZfOPRG6Jan5Q" -X POST -d 'soul123456' http://api.algohub.org/password/change

# 2 User

Method: GET

URL: <https://api.algohub.org/user/username>

Curl example:

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZSIsImV4cCI6MTQ0OTA0NzM0NSwicGFzIjoiSzhIcjI0bFMifQ.BUJ_2bpdHCytR4gkdnsgBc1b3EIWCt0rGqAd6h46AylKiOwGxE5ulRFVn3NYWgrgS21W3TSPyGJA3Cpk5AArvQ" -X GET  http://api.algohub.org/user/soulmachine>

## 2.1 Get user

Method: Get

URL: <https://api.algohub.org/user/username>

Curl example:

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZSIsImV4cCI6MTQ0OTA0NzM0NSwicGFzIjoiSzhIcjI0bFMifQ.BUJ_2bpdHCytR4gkdnsgBc1b3EIWCt0rGqAd6h46AylKiOwGxE5ulRFVn3NYWgrgS21W3TSPyGJA3Cpk5AArvQ" -X DELETE  http://api.algohub.org/user/soulmachine>

## 2.2 Update

Method: POST

URL: <https://api.algohub.org/user/username>

Curl example:

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZSIsImV4cCI6MTQ0OTA0NzM0NSwicGFzIjoiSzhIcjI0bFMifQ.BUJ_2bpdHCytR4gkdnsgBc1b3EIWCt0rGqAd6h46AylKiOwGxE5ulRFVn3NYWgrgS21W3TSPyGJA3Cpk5AArvQ" -X PUT  http://api.algohub.org/user/soulmachine -d \
    '{
      "id" : 3,
      "username" : "soulmachine",
      "email" : "soulmachine@gmail.com",
      "gender" : "Male",
      "version" : 2,
      "occupation" : "Professional",
      "enabled" : true,
      "admin" : false,
      "birthday" : null,
      "country" : null,
      "language" : null,
      "industry" : null,
      "avatar" : null,
      "website" : "http://www.soulmachine.me",
      "registered_at" : 1448442480000,
      "updated_at" : 1448442480000
    } '
 
## 2.3 Delete user

Method: DELETE

URL: <https://api.algohub.org/user/username>

Curl example:

    curl -i -H "Content-Type: application/json" -H "X-Auth-Token: eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJzb3VsbWFjaGluZSIsImV4cCI6MTQ0OTA0NzM0NSwicGFzIjoiSzhIcjI0bFMifQ.BUJ_2bpdHCytR4gkdnsgBc1b3EIWCt0rGqAd6h46AylKiOwGxE5ulRFVn3NYWgrgS21W3TSPyGJA3Cpk5AArvQ" -X DELETE  http://api.algohub.org/user/soulmachine