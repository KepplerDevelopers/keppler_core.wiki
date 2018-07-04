Entrar al siguiente link: https://www.google.com/recaptcha/intro/v3beta.html

Colocar la etiqueta y la url de la página en producción

Colocar la `site_key` y la `secret_key` en el `secrets.yml` de la siguiente manera:

```
production:
  ...
  site_key: my_site_key # por ejemplo
  secret_key: my_secret_key
  ...
```