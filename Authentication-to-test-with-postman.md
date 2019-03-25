In order to test with postman when it is needed an authenticated user, you will need to send in the header of the message something like this:
`{Authentication: JWT [jwt_token]}`

![Postman](https://i.postimg.cc/xdGBTNYK/Captura.png)

Take note that, to use this, you will need to use the APIView services. For reference consult `HelloWorld` situated in `authentication/views.py` and `authentication/urls.py`