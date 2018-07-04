Entrar al siguiente link: https://www.google.com/recaptcha/admin

** Asegúrate que estás usando ReCaptcha v2 **

Colocar la etiqueta y la url de la página en producción

Colocar la `site_key` y la `secret_key` en el `secrets.yml` de la siguiente manera:

```
production:
  ...
  site_key: my_site_key
  secret_key: my_secret_key
  ...
```

Si esto no funciona, verificar las variables de entorno del servidor:

`ssh dokku@167.99.152.25 config myapp`

Y agregar a esta lista, las variables que queremos agregar:

`ssh dokku@167.99.152.25 config:set myapp recaptcha_site_key="MySiteKey"`

y 

`ssh dokku@167.99.152.25 config:set myapp recaptcha_secret_key="MySecretKey"`