# 📑 Proyecto CRUD con Optimización de Consultas

## 1. Descripción de la Aplicación
Este proyecto es una **aplicación web CRUD** (Create, Read, Update, Delete) desarrollada en **Node.js con Express** para el backend, conectada a una base de datos **MongoDB**.  
La aplicación permite:
- Registrar productos con sus datos principales.  
- Consultar y listar todos los productos disponibles.  
- Actualizar información de un producto existente.  
- Eliminar productos de la base de datos.  

El frontend se comunica con el backend a través de una **API REST** (`/api/products`), garantizando la interacción entre cliente y servidor.

---

## 2. Desafíos de Optimización Encontrados
Durante el desarrollo se identificaron los siguientes retos:  
- Velocidad de respuesta al realizar búsquedas en colecciones extensas.  
- Manejo de múltiples solicitudes simultáneas hacia la base de datos.  
- Estructuración del esquema de datos, evitando campos redundantes.  
- Prevención de bloqueos o demoras en operaciones CRUD.  

---

## 3. Estrategias de Optimización Aplicadas
- **Índices en MongoDB** en campos clave (`nombre`, `categoria`).  
- **Consultas específicas con proyección** para devolver solo lo necesario.  
- **Manejo de errores con try/catch** para mayor estabilidad.  
- **Paginación** en consultas grandes para optimizar la carga.  
- **Conexión persistente con Mongoose** para mejorar la eficiencia.  

---

## 4. Herramientas y Tecnologías
- **Node.js + Express** → Backend y rutas CRUD.  
- **MongoDB + Mongoose** → Gestión de datos no relacional.  
- **Dotenv** → Variables de entorno.  
- **CORS** → Comunicación segura entre frontend y backend.  
- **Nodemon** → Entorno de desarrollo.  
- **MongoDB Compass** → Visualización de datos.  

---

## 5. Resultados de las Optimizaciones
| Operación             | Antes de Optimizar | Después de Optimizar |
|------------------------|--------------------|-----------------------|
| Consulta de productos  | Alta latencia      | Respuesta más rápida con índices |
| Inserción de datos     | Correcta pero lenta | Mejor rendimiento con conexión persistente |
| Lectura de documentos  | Campos innecesarios | Proyección de campos específicos |
| Manejo de duplicados   | Riesgo de repetición | Validación con esquema Mongoose |

---

## 6. Conclusiones
Este proyecto cumple con los **requisitos de la Unidad 3**:  
- Implementa un CRUD funcional.  
- Identifica y documenta los desafíos de optimización.  
- Aplica estrategias efectivas para mejorar consultas.  
- Utiliza herramientas modernas para optimización en MongoDB.  

✅ La aplicación es **funcional, eficiente y cumple con todos los objetivos planteados**.

---


