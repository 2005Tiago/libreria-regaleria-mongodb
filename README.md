# Sistema de Gestión para Librería Escolar y Regalería

## Descripción del proyecto

Este proyecto consiste en el diseño de una base de datos NoSQL orientada a documentos para un sistema de gestión de una librería escolar y regalería.

El sistema busca administrar el catálogo de productos, el stock disponible, la información de los clientes y el registro de las ventas realizadas. El negocio comercializa útiles escolares, artículos de oficina y productos de regalería, por lo que necesita una base de datos flexible que permita almacenar productos con características diferentes sin depender de una estructura rígida.

La base de datos tendrá un papel fundamental al organizar toda la información del negocio y permitir consultas rápidas para la gestión diaria, como controlar el inventario, registrar ventas y consultar el historial de compras de los clientes.

---

# Modelado conceptual orientado a documentos

Se propone un modelo basado en cuatro colecciones principales:

- `productos`
- `categorias`
- `clientes`
- `ventas`

Cada colección fue diseñada considerando la forma en que la aplicación accederá a la información.

## Colección: productos

Cada documento representa un producto disponible para la venta.

Todos los productos comparten información básica como nombre, precio y stock, mientras que las características específicas se almacenan dentro de un documento anidado llamado `detalles`.

### Ejemplo de un cuaderno

```json id="hzs6pd"
{
  "_id": "prod001",
  "nombre": "Cuaderno Universitario A4",
  "categoriaId": "cat001",
  "precio": 7800,
  "stock": 35,
  "marca": "Éxito",
  "detalles": {
    "hojas": 100,
    "rayado": "Cuadriculado",
    "tamaño": "A4"
  }
}
```

### Ejemplo de una mochila

```json id="yapgfu"
{
  "_id": "prod002",
  "nombre": "Mochila Escolar Negra",
  "categoriaId": "cat002",
  "precio": 32000,
  "stock": 12,
  "marca": "Urban",
  "detalles": {
    "material": "Poliéster",
    "capacidad": "25 litros",
    "color": "Negro"
  }
}
```

### Ejemplo de una taza de regalo

```json id="wqwt33"
{
  "_id": "prod003",
  "nombre": "Taza Motivacional",
  "categoriaId": "cat003",
  "precio": 8500,
  "stock": 20,
  "detalles": {
    "material": "Cerámica",
    "capacidad": "350 ml",
    "color": "Blanco"
  }
}
```

El documento `detalles` permite que cada tipo de producto tenga atributos propios sin modificar la estructura de toda la colección.

---

## Colección: categorías

Las categorías organizan los distintos tipos de productos.

### Ejemplos

```json id="jxbwse"
{
  "_id": "cat001",
  "nombre": "Cuadernos"
}
```

```json id="x5tzj7"
{
  "_id": "cat002",
  "nombre": "Mochilas"
}
```

```json id="d0ts2z"
{
  "_id": "cat003",
  "nombre": "Regalería"
}
```

---

## Colección: clientes

Cada documento almacena la información básica de un cliente.

### Ejemplo

```json id="qqg53g"
{
  "_id": "cli001",
  "nombre": "María López",
  "telefono": "2615551234",
  "email": "maria@email.com"
}
```

---

## Colección: ventas

Cada documento representa una venta realizada.

Los productos vendidos se almacenan dentro del mismo documento para conservar el detalle exacto de la compra.

### Ejemplo

```json id="jlwm5g"
{
  "_id": "ven001",
  "clienteId": "cli001",
  "fecha": "2026-08-18",
  "estado": "Pagado",
  "productos": [
    {
      "productoId": "prod001",
      "nombre": "Cuaderno Universitario A4",
      "precio": 7800,
      "cantidad": 2
    },
    {
      "productoId": "prod003",
      "nombre": "Taza Motivacional",
      "precio": 8500,
      "cantidad": 1
    }
  ],
  "total": 24100
}
```

---

# Esquema de relaciones entre colecciones

- Un producto pertenece a una categoría.
- Un cliente puede realizar múltiples ventas.
- Cada venta puede incluir uno o varios productos.
- Los productos conservan su identificador original, pero también almacenan el nombre y el precio correspondiente al momento de la compra.

---

# Fundamentación de la lógica no relacional

El diseño fue realizado considerando las consultas más habituales que realizaría una librería escolar y regalería, aprovechando las ventajas del modelo orientado a documentos de MongoDB.

## Uso de documentos anidados (Embedded Documents)

### Campo `detalles` en productos

Se decidió almacenar las características específicas dentro del documento `detalles`.

Esta decisión permite que cada producto tenga únicamente los atributos que necesita.

Por ejemplo:

- Un cuaderno tiene cantidad de hojas y tipo de rayado.
- Una mochila tiene capacidad y material.
- Una taza tiene capacidad y color.

De esta forma se evita crear numerosos campos vacíos o múltiples colecciones para cada tipo de producto.

### Productos dentro de las ventas

Los productos vendidos se almacenan como documentos embebidos dentro de cada venta.

Esta decisión permite:

- Mostrar el comprobante completo con una única consulta.
- Conservar el precio histórico de cada producto aunque posteriormente cambie.
- Reducir la cantidad de consultas necesarias para visualizar una venta.

## Uso de referencias (References)

### Categorías

Los productos almacenan únicamente `categoriaId`.

Esta decisión evita duplicar el nombre de la categoría en numerosos documentos y facilita futuras modificaciones.

### Clientes

Las ventas guardan una referencia mediante `clienteId`, permitiendo mantener los datos personales del cliente en una única colección y evitando inconsistencias.

### Productos

Cada producto vendido conserva su `productoId`, lo que permite consultar posteriormente información adicional del catálogo cuando sea necesario.

---

# Patrones de acceso previstos

Las consultas más frecuentes del sistema serán:

- Buscar productos por nombre.
- Filtrar productos por categoría.
- Consultar el stock disponible.
- Registrar una nueva venta.
- Obtener el historial de compras de un cliente.
- Visualizar el detalle completo de una venta.
- Identificar productos con bajo stock para su reposición.

El modelo fue diseñado priorizando estas operaciones para aprovechar el rendimiento de lectura que ofrece MongoDB.

---

# Tecnologías previstas

- MongoDB
- MongoDB Compass
- Git
- GitHub