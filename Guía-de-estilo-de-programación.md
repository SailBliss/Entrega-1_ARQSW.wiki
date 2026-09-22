# Guía de estilo de programación

El equipo **Sync** utiliza **Laravel Pint** para mantener un estilo de código uniforme en el proyecto.

## Laravel Pint

Después de instalar las dependencias:

```bash
composer install
```

Para corregir automáticamente el formato del código:

```bash
./vendor/bin/pint
```

En Windows:

```powershell
.\vendor\bin\pint
```

Para verificar el estilo sin modificar archivos:

```bash
./vendor/bin/pint --test
```

Antes de realizar un `commit` o `push`, cada integrante debe ejecutar:

```bash
./vendor/bin/pint
php artisan test
git status
```

---

## Convenciones básicas

- Clases: **PascalCase**
  - `WatchController`
  - `OrderItem`

- Métodos y variables: **camelCase**
  - `addToCart()`
  - `$orderTotal`

- Modelos: singular y PascalCase.
  - `User`
  - `Watch`
  - `Order`

- Controladores: deben terminar en `Controller`.

- Vistas: utilizar Blade (`.blade.php`).

- Migraciones: utilizar nombres descriptivos.
  - `create_watches_table`
  - `add_is_admin_to_users_table`

- Utilizar nombres claros y evitar abreviaturas innecesarias.

- Agregar comentarios únicamente cuando expliquen algo que no sea evidente leyendo el código.

---

## Autoría

Cada archivo creado o modificado debe indicar su autor en la parte superior:

```php
<?php

/*
 * Author: Nombre del integrante
 */
```

---

## Antes de hacer push

Cada integrante debe comprobar:

- [ ] El código funciona.
- [ ] Laravel Pint fue ejecutado.
- [ ] Las pruebas funcionan.
- [ ] No se está subiendo `.env`.
- [ ] El commit corresponde a la tarea realizada.
- [ ] El código cumple las reglas de programación del proyecto.

El arquitecto podrá solicitar correcciones antes de integrar cambios que no cumplan esta guía.