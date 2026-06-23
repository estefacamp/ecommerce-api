🛒 E-commerce API — TalentoTech
API REST desarrollada con Spring Boot y MySQL como proyecto final del curso Java/Spring Boot de TalentoTech.

🚀 Tecnologías
Java + Spring Boot
Spring Data JPA / Hibernate
MySQL
Maven
📦 Estructura de paquetes
com.techlab.ecommerce         → clase principal (EcommerceApplication)
com.techlab.productos         → entidad Producto y su CRUD
com.techlab.pedidos           → entidades Pedido y LineaPedido
com.techlab.usuarios          → entidad Usuario
com.techlab.excepciones       → StockInsuficienteException + ManejadorExcepciones
com.techlab.config            → WebConfig (CORS global)
⚙️ Configuración
Requisitos previos
Java 17+
MySQL corriendo localmente
Maven
Base de datos
Crear la base de datos en MySQL:

sql
CREATE DATABASE ecommerce_db;
Configurar las credenciales en src/main/resources/application.properties:

properties
spring.datasource.url=jdbc:mysql://localhost:3306/ecommerce_db
spring.datasource.username=tu_usuario
spring.datasource.password=tu_contraseña
spring.jpa.hibernate.ddl-auto=update
Ejecutar el proyecto
bash
./mvnw spring-boot:run
La API queda disponible en http://localhost:8080

📡 Endpoints
Productos
Método	Endpoint	Descripción
GET	/api/productos	Listar todos los productos
GET	/api/productos/{id}	Obtener producto por ID
POST	/api/productos	Crear producto
PUT	/api/productos/{id}	Actualizar producto
DELETE	/api/productos/{id}	Eliminar producto
Usuarios
Método	Endpoint	Descripción
GET	/api/usuarios	Listar usuarios
POST	/api/usuarios	Crear usuario
Pedidos
Método	Endpoint	Descripción
GET	/api/pedidos	Listar pedidos
POST	/api/pedidos	Crear pedido (con validación de stock)
✅ Funcionalidades destacadas
CRUD completo de productos
Gestión de usuarios y pedidos
Validación de stock al crear un pedido (@Transactional)
Manejo global de excepciones con @RestControllerAdvice
CORS configurado globalmente para integración con frontend
🔗 Repositorio frontend
talentotechproyecto

👩‍💻 Autora
Estefanía Campisi — @estefacamp  

