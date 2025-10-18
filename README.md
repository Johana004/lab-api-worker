# 📘 Laboratorio 2: API + Worker + BD (Docker)

## 🧾 Descripción
Este proyecto implementa una arquitectura simple con:
- Una **API REST** desarrollada con Node.js y Express.
- Un **Worker** que consume datos de https://dummyjson.com cada minuto y los inserta en la base de datos evitando duplicados.
- Una **base de datos PostgreSQL** para almacenar los productos.
- Un panel de administración con Adminer.
- Todo corre en contenedores Docker con `docker-compose`.

## 🛠️ Tecnologías utilizadas
- Node.js 20  
- Express  
- node-cron  
- PostgreSQL 16  
- Adminer  
- Docker y Docker Compose

## 📂 Estructura del proyecto
```
lab-api-worker/
├─ docker-compose.yml
├─ .env
├─ api/
│  ├─ Dockerfile
│  ├─ package.json
│  └─ server.js
└─ worker/
   ├─ Dockerfile
   ├─ package.json
   └─ worker.js
```

## ⚙️ Variables de entorno (.env)
```
POSTGRES_DB=labdb
POSTGRES_USER=app
POSTGRES_PASSWORD=app
DB_HOST=db
DB_PORT=5432
DB_SSL=false
CRON=*/1 * * * *
```

## 🐳 Instalación y ejecución
1. **Clonar o descargar el proyecto**  
2. **Instalar dependencias locales (genera package-lock.json)**  
   ```bash
   cd api
   npm install
   cd ../worker
   npm install
   cd ..
   ```
3. **Levantar los contenedores**
   ```bash
   docker compose up -d --build
   ```
4. **Verificar que los contenedores están corriendo**
   ```bash
   docker ps
   ```

## 🌐 Endpoints de la API
| Método | URL                    | Descripción                    |
|--------|-------------------------|---------------------------------|
| GET    | `/api/health`          | Verifica si la API está activa |
| GET    | `/api/products`       | Devuelve la lista de productos |

Ejemplo:
```bash
curl http://localhost:3000/api/health
curl http://localhost:3000/api/products
```

## 🧰 Acceder a la Base de Datos con Adminer
1. Abrir en el navegador [http://localhost:8080](http://localhost:8080)  
2. Ingresar:
   - Sistema: PostgreSQL
   - Servidor: db
   - Usuario: app
   - Contraseña: app
   - Base de datos: labdb

3. Ver tabla `products` y registros insertados por el Worker.

## ⏰ Worker automático
El Worker se ejecuta cada minuto (`*/1 * * * *`) y:
- Consulta 5 productos de https://dummyjson.com/products
- Inserta los datos en la tabla `products`
- Evita duplicados usando `ON CONFLICT (external_id) DO NOTHING`

Para cambiar la frecuencia:
```
CRON=0,45 * * * *
```
Reinicia Docker:
```bash
docker compose down
docker compose up -d --build
```

## 📸 Evidencias sugeridas
- Captura de la API corriendo (`/api/health`)
- Captura de productos insertados (`/api/products`)
- Captura de Adminer con registros
- Salida de `docker ps`

## 🧹 Comandos útiles
```bash
docker compose down
docker logs lab-api-worker-api-1
docker logs lab-api-worker-worker-1
docker compose up -d --build
```

## ✅ Rúbrica de evaluación
| Criterio                               | Puntos |
|-----------------------------------------|--------|
| Stack Docker funcional (API, DB, Worker) | 35     |
| Polling + deduplicación (external_id)   | 25     |
| Evidencias (screenshots) + README.md    | 20     |
| Buenas prácticas básicas               | 10     |
| Código comentado                       | 10     |

---
📌 *Proyecto desarrollado como parte del Laboratorio 2: API + Worker + BD con Docker (Node.js + PostgreSQL).* 🚀
