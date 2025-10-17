# Práctica 1 – Sistema de Bases de Datos Federadas (SBDF)

## 🧩 Descripción
Implementación de un sistema federado con **PostgreSQL** y **MySQL** usando **Docker Compose**.  
El federador (PostgreSQL con FDW) integra ambas fuentes bajo el modelo **Global-As-View (GAV)** mediante la vista `global_orders`.

---

## 🚀 Estructura del proyecto
```
.
├── docker-compose.yml
└── init
    ├── federator/
    │   └── 01_enable_fdw.sql
    ├── mysql/
    │   ├── 01_schema.sql
    │   ├── 02_load.sql
    │   └── orders_mysql.csv
    └── pg/
        ├── 01_schema.sql
        ├── 02_load.sql
        └── orders_pg.csv
```

---

## ⚙️ Pasos de ejecución

### 1️⃣ Levantar el entorno
```bash
docker compose up -d
```

### 2️⃣ Verificar contenedores
```bash
docker ps
```

### 3️⃣ Comprobar datos en las fuentes
```bash
docker exec -it pg_source psql -U srcuser -d ventas_pg -c "SELECT * FROM orders_pg;"
docker exec -it mysql_source mysql -u root -prootpass -e "USE ventas_mysql; SELECT * FROM orders_mysql;"
```

### 4️⃣ Conectarse al federador
```bash
docker exec -it pg_federator psql -U feduser -d globaldb
```

### 5️⃣ Ejecutar los scripts SQL en `init/federator/`
Esto crea las conexiones FDW, las tablas foráneas y la vista global `global_orders`.

### 6️⃣ Consultar el modelo global
```sql
SELECT * FROM global_orders;
```

---

## 🧠 Consultas de ejemplo

- Ventas totales por canal  
  ```sql
  SELECT channel, SUM(amount) FROM global_orders GROUP BY channel;
  ```

- Filtro por fecha  
  ```sql
  SELECT * FROM global_orders WHERE order_date BETWEEN '2025-09-01' AND '2025-09-05';
  ```

---
