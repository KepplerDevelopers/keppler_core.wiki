# Creación de módulos anidados

## Generación de módulos
Generar tantos módulos se vayan a crear mediante el comando `rails g keppler_scaffold <module_name> <attributes>` tomando en cuenta que el último o "módulo hijo", debe contener como atributo un <module_name>_id que hará referencia al id del módulo padre.
Tomaremos el ejemplo de dos módulos, llamados `Father` y `Son`.
Así que el atributo del módulo hijo sería `father_id:integer`

## Relación de modelos
En el modelo del módulo principal (o módulo padre) se coloca la pertenencia del módulo hijo con:
```ruby
has_many :sons
```
Y en el modelo secundario, colocar la pertenencia al módulo anterior con:
```ruby
belongs_to :father
```

## Rutas
El `resources` del módulo hijo debe ir dentro del `resources` del módulo padre de la siguiente manera:
```ruby
    resources :father do
      get '(page/:page)', action: :index, on: :collection, as: ''
      get '/clone', action: 'clone'
      delete(
        action: :destroy_multiple,
        on: :collection,
        as: :destroy_multiple
      )
      resources :son do
        get '(page/:page)', action: :index, on: :collection, as: ''
        get '/clone', action: 'clone'
        delete(
          action: :destroy_multiple,
          on: :collection,
          as: :destroy_multiple
        )
      end
    end
```

Y los paths del módulo `Son` serían ->
```ruby
# Index: 
admin_father_sons_path(@father_son)
# New: 
new_admin_father_son_path(@father_son)
# Show: 
admin_father_son_path(@father_son, @son)
# Edit: 
edit_admin_father_son_path(@father_son, @son)
# Clone: 
admin_father_son_clone_path(@father_son, @son)
```

## Controladores
Mientras el controlador del primer módulo se queda igual, el controlador del segundo módulo, debe crearse un módulo privado como:
```ruby
private

def set_father
   @father_son = Father.find(params[:father_id])
end
```
Mientras que en la cabecera del controlador, debe agregarse:
```ruby
before_action :set_father
```

## Vistas
A los paths que regularmente no se les coloca nada, como al Index o New, ahora se les colocará como parámetro, la variable `@father_son` para encontrar el módulo padre al que pertenecen, por ejemplo: 
```ruby
new_father_son_path(@father_son)
```

Por otra parte, a los paths a los que generalmente se les pasa como parámetro la variable del objeto en específico, como Show, Edit o Clone, ahora se le pasarán como parámetros ambas variables, por ejemplo:
```ruby
edit_admin_father_son_path(@father_son, @son)
```

En el `views/son/_form.html.haml`, el simple_form se colocaría de la siguiente manera:
```ruby
= simple_form_for [:admin, @father_son, @son] do |f|
```

El `views/son/_listing.html.haml`, como está dentro de un bucle con la variable local `son`, se le pasaría como segundo parámetro esta variable, sin arroba (@), por ejemplo:
```ruby
= link_to admin_father_son_path(@father_son, son)
```