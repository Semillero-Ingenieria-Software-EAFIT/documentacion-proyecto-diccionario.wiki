# 🏗️ Arquitectura de Django  

Django sigue una arquitectura **MTV (Model - Template - View)**, que es similar al clásico **MVC (Model - View - Controller)** pero adaptada a la filosofía de Django.  

---

## 📌 Componentes principales

### 1. **Model (Modelo)**
- Define la estructura de la base de datos mediante clases de Python.  
- Cada modelo corresponde normalmente a una tabla.  
- Se encargan de las relaciones, validaciones de datos y consultas.  

### 2. **Template (Plantilla)**
- Son los archivos HTML que definen la capa de presentación.  
- Utilizan el motor de plantillas de Django (`{{ }}`, `{% %}`).  
- No deben contener lógica compleja, solo mostrar datos enviados desde la vista.  

### 3. **View (Vista)**
- Reciben la petición del usuario (request).  
- Interactúan con los modelos para obtener datos.  
- Preparan un **contexto** y lo envían a los templates.  
- En Django pueden ser **Function-Based Views (FBV)** o **Class-Based Views (CBV)**.  

---

## 🔄 Flujo de una petición en Django

1. El usuario hace una petición a través del navegador.  
2. Django busca la URL correspondiente en `urls.py`.  
3. Esa URL está asociada a una **View**.  
4. La **View** interactúa con los **Models** para obtener/guardar datos.  
5. La **View** prepara un contexto y lo pasa a un **Template**.  
6. El **Template** renderiza una respuesta HTML que se envía al navegador.  

---

## 📷 Diagrama MTV

<img width="850" height="368" alt="image" src="https://github.com/user-attachments/assets/49d202ef-b3fc-4712-b377-6c0e99b0e27c" />

---

## 📌 Comparación MTV vs MVC

| Concepto en Django | Equivalente en MVC |
|---------------------|---------------------|
| **Model**          | Model              |
| **Template**       | View               |
| **View**           | Controller         |

---

✅ Esta arquitectura permite que el código esté **modularizado, escalable y mantenible**, separando claramente la lógica de negocio, la lógica de presentación y la gestión de datos.
