# Base de Datos - Sistema de Gestión de Catequesis Parroquial

## Descripción

Este repositorio contiene el script DDL (Data Definition Language) para la creación de la estructura de la base de datos del Sistema de Gestión de Catequesis.

## Plataforma de Base de Datos

El script está diseñado y escrito para **Microsoft SQL Server 2012** o versiones superiores, utilizando la sintaxis estándar de **T-SQL**.

## Contenido del Script

El archivo principal (`SCRIPT_CATEQUESIS.sql` o el nombre asignado) incluye las siguientes definiciones:

1.  **Creación de Esquemas:** Define los tres esquemas lógicos utilizados para organizar las tablas:
    * `Configuracion`
    * `Proceso`
    * `Seguridad`
2.  **Creación de Tablas:** Contiene las sentencias `CREATE TABLE` para todas las entidades del modelo, ubicando cada tabla dentro de su esquema correspondiente.
3.  **Definición de Restricciones:** Incluye las sentencias `ALTER TABLE` para establecer:
    * Claves Primarias (PK).
    * Claves Foráneas (FK) para definir las relaciones entre tablas (incluyendo referencias entre esquemas).
    * Restricciones `UNIQUE` para garantizar la unicidad de datos clave.
    * Restricciones `CHECK` para validar dominios de valores según las reglas de negocio.
4.  **Comentarios (Metadatos):** Utiliza `sp_addextendedproperty` para añadir comentarios descriptivos tanto a las tablas como a sus columnas, documentando el propósito de cada elemento dentro de la base de datos.
5.  **Datos de Prueba:** Incorpora sentencias `INSERT INTO` al final del script para poblar las tablas con registros de ejemplo, permitiendo verificar la estructura y las restricciones inmediatamente después de la creación.

## Estado

El script está completo y listo para su ejecución en una instancia compatible de Microsoft SQL Server. Contiene toda la lógica DDL necesaria para construir la estructura de la base de datos y datos iniciales para pruebas.

## Ejecución

Para crear la base de datos:

1.  Cree una base de datos vacía en SQL Server.
2.  Asegúrese de estar en el contexto de esa base de datos (`USE [NombreDeSuDB];`).
3.  Ejecute el script DDL proporcionado en su totalidad.

Esto generará los esquemas, tablas, restricciones y cargará los datos de prueba.
