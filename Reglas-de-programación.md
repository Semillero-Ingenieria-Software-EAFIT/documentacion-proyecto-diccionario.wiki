# 📌 Reglas de Programación en Django  

Este documento define las reglas esenciales de programación que deben cumplirse en el desarrollo del proyecto en Django.  
Si alguien realiza un *push* que no siga estas reglas, deberá ser remitido a esta documentación.  

---

## 📌 Reglas para Vistas (`views.py`)  
- ❌ Nunca usar `print()` para depuración en vistas (usar logging de Django).  
- ✅ Mantener las vistas lo más “delgadas” posible; la lógica de negocio debe ir en **services** o **managers**.  
- ✅ Usar **Class-Based Views (CBV)** en lugar de **Function-Based Views (FBV)** cuando sea posible.  
- ✅ Retornar siempre un `HttpResponse`, `JsonResponse` o `render()`.  
- ✅ Enviar datos a los templates mediante un diccionario `context`.  
- ❌ No incluir validaciones directamente aquí; usarlas en **Forms** o **Serializers**.  

---

## 📌 Reglas para Modelos (`models.py`)  
- ✅ Cada tabla debe tener un modelo correspondiente.  
- ✅ Incluir un docstring con la descripción del modelo y sus campos.  
- ✅ Definir relaciones explícitas (`ForeignKey`, `OneToOneField`, `ManyToManyField`).  
- ✅ Usar `Meta` para definir `ordering`, `db_table` si es necesario, y `verbose_name`.  
- ✅ Implementar `__str__` para mejorar la legibilidad.  
- ❌ No poner lógica de negocio pesada aquí, solo validaciones de datos y métodos relacionados.  
- ✅ Usar **Managers** personalizados para consultas más complejas.  

---

## 📌 Reglas para Templates (`templates/`)  
- ✅ Todas las vistas deben estar en formato **Django Templates** (`.html`).  
- ✅ Cada template debe extender de `base.html` o del layout general del proyecto.  
- ❌ Nunca abrir y cerrar Python dentro de templates; usar sintaxis Django (`{{ }}`, `{% for %}`, etc.).  
- ✅ Evitar lógica compleja en los templates; esta debe resolverse en las views o tags/filters.  
- ✅ Organizar templates en carpetas por aplicación (ejemplo: `users/index.html`).  
- ❌ No tener textos quemados, usar `i18n` (`{% trans %}` o `gettext_lazy`).  

---

## 📌 Reglas para URLs (`urls.py`)  
- ✅ Toda ruta debe estar asociada a una **view**, nunca definir lógica aquí.  
- ✅ Usar `path()` o `re_path()` con nombres de rutas (`name="users_list"`) para evitar *hardcodear* URLs en templates.  
- ✅ Mantener un archivo `urls.py` en cada aplicación, e incluirlo en el `urls.py` principal.  
- ✅ Agrupar rutas por aplicación y propósito.  

---

## 📌 Reglas Generales  
- ✅ Usar **migraciones** (`makemigrations`, `migrate`) para cualquier cambio en la base de datos.  
- ✅ Usar **black** o **ruff** para formatear el código antes de hacer *commit*.  
- ✅ Todo código debe ser revisado mediante *pull requests* antes de fusionarse con `main`.  
- ✅ Usar inglés en nombres de clases, métodos, variables, migraciones y templates.  
- ✅ Manejar configuración sensible con `.env` y `django-environ`, nunca hardcodear secretos en el código.  
- ✅ Activar `DEBUG = False` en producción y manejar `ALLOWED_HOSTS`.  

---

# 📝 Estándares de Nombramiento  

| Elemento                | Convención                                   | Ejemplo correcto                | Ejemplo incorrecto        |
|--------------------------|-----------------------------------------------|---------------------------------|---------------------------|
| **Clases (Models, Views, Forms, etc.)** | `PascalCase` (Singular)                | `User`, `UserForm`, `OrderView` | `users`, `userform`       |
| **Métodos**              | `snake_case`                                | `get_user_orders()`, `save_data()` | `GetUserOrders()`, `saveData()` |
| **Variables**            | `snake_case`                                | `user_name`, `order_list`       | `UserName`, `OrderList`   |
| **Migraciones**          | auto-generadas por Django, pero usar nombres descriptivos en los modelos | `add_status_to_orders` | `AddStatusOrders` |
| **URLs (names)**         | snake_case                                  | `users_list`, `orders_detail`   | `userList`, `OrdersDetail` |
| **Templates**            | snake_case y carpetas por aplicación         | `users/index.html`              | `UsersIndex.html`, `userIndex.html` |
| **Carpetas de apps**     | snake_case                                  | `users`, `orders`               | `Users`, `OrdersList`     |
| **Relaciones ORM**       | en singular y `snake_case`                   | `user = models.ForeignKey(User, ...)` | `UserID = models.ForeignKey(...)` |
| **Constantes**           | `UPPER_SNAKE_CASE`                          | `MAX_ATTEMPTS`, `API_KEY`       | `MaxAttempts`, `apiKey`   |
