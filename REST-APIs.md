## 1. Authentication

## 1.1 Register

Method: Post

URL: <https://api.algohub.org/register>

Curl example:

    curl -i -H "Content-Type: application/json" -X POST  http://api.algohub.org/register -d \
    '{
      "username" : "soulmachine",
      "password":"soul123",
      "email" : "soulmachine@gmail.com",
      "gender" : "Male",
      "occupation" : "Professional",
      "captcha":{
        "vendor":"recaptcha",
        "response":"03AHJ_VuvIo-iUau1vI50atASYj8bQAbNPHMMzG5STL1WFlLJuQuMvT0nxVHa45UP5xV7EFjENYmvYr0aP3NsIuPVpI2_bbKKE_Dl2A1_uAZ3uK-tytBE69bSkMD1emE9Qhm9dz7evqMMdrR9HVfaRhKPkhHjc8xR2xkAhnXgNAfW3pz4trj98ya_xxg4f5sulOi9EHxrSp6ulxwA9uYq2_P09KwvEBNM_okR8rObpC74LvdIl23NwxyE8-NEQbZncC9cCEpiTPxRKlVXaQZzeRKtw2Zpqi5iVkaSHWF2SbS55npUuOEao4GYJsE_lIJbExhuv3cK_28OB47MI59yIHJ6z5S-3cz0YidmT-eQ6NHJ4Fne3dASKE7S3lsu2cAQzcoi6R_O55YHulzbNa0GbU4fj1zKIr3LdzEPQIUGPAxAGrXgArKdsLQ_XN1ztwjOBXFucvDp8WYFscFaMvrcwM8IGdHaHpa7g6C0BjlYAl_cHeCZbtzNwzx2UG1JMZS9HGOPqOnnZ-vN-4xD4pWU9kXGEq4ccI1MWyXDY51AIO1cjXbV_UVodiywYDp3uSCMcHLNrD6RPfw5n4PcX-0HNffTF2IBctVii_VCMEN7YJwrUI2Bq0rJnFhdBSEKx63qEU8hsddjRtI-ZYAeou2F_iqgaq_qjhRf-S_5nkoWP5BvxwvZ_wlp7Td7JDnXaycjP6MxJPyqp6Eush3-s7wd-rz0wl_5wUR7XJIenfkJ9_T69m6jw4P7RgVP3cdW4d56qOJJ9ZNhXinRZYxge8IWPIBpij0AgwFJtp-tchQHVOs6JOS3S5VCv-UsvUip_XvHyfxVhGX7xhwEsZAzGQPBXugjRHtpGxod2Ld1AAg9nCcJUwm1mwlrDvP8",
        "remoteip":"209.119.69.254"
      }
    }'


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