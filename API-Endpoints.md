Login Api Endpoint:
-------------------------

- /rest-auth/login/ (POST)

    - username (string)
    - password (string)

Registration Api Endpoint:
----------------------------

- /rest-auth/registration/ (POST)

    - username
    - email
    - password1
    - password2

- /rest-auth/registration/verify-email/ (POST)

    - key

Password Reset Api Endpoint:
------------------------------
- /rest-auth/password/reset/ (POST)

    - email

- /rest-auth/password/reset/confirm/ (POST)

    - uid
    - token
    - new_password1
    - new_password2
.. note:: uid and token are sent in email after calling /rest-auth/password/reset/

- /rest-auth/password/change/ (POST)

    - new_password1
    - new_password2
    - old_password

User Details Api Endpoints:
-----------------------------
- /rest-auth/user/ (GET)

- /rest-auth/user/ (PUT/PATCH)

    - username
    - first_name
    - last_name
    - email