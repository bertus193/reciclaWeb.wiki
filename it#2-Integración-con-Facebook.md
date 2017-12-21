Para la integración mediante `Login` de Facebook se debe crear una nueva aplicación desde:

[http://developers.facebook.com](http://developers.facebook.com)

Una vez creada desde: `Settings -> Basic` se debe hacer click a `Add platform`

Pedirá los siguientes campos:

1. **Google Play Package Name**: Se obtiene desde el archivo config.xml del proyecto, ejemplo: `<widget id="io.ionic.reciclaClient" version="0.0.1" [...]`

2. **Class Name**: El nombre de la clase que llama al método login: `HomePage`

3. **Key Hashes**: Para este campo se deberá ejecutar el siguiente comando:

```
$ keytool -exportcert -alias androiddebugkey -keystor
e ~/.android/debug.keystore | openssl sha1 -binary | openssl base64
```

Mostrará un string de 18 caracteres que será el que se deberá utilizar.

La URL de privacy se puede generar desde:

[https://privacypolicies.com/](https://privacypolicies.com/)