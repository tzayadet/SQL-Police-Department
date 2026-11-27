<p align="center"><a href="https://tzayadet.github.io/SQL-Police-Department/"><img src="https://raw.githubusercontent.com/tzayadet/CTF/main/docs/assets/ctf-arena.png?v=embroidered" alt="Bandera morada y radar de la serie CTF Arena" width="100%"></a></p>

<h1 align="center">SQL Police Department</h1>

<p align="center">
  <a href="https://tzayadet.github.io/SQL-Police-Department/"><img src="https://img.shields.io/badge/Abrir-Portada-CCFA59?style=for-the-badge&amp;labelColor=161322" alt="Abrir la portada"></a>
  <a href="https://tzayadet.github.io/CTF/"><img src="https://img.shields.io/badge/Serie-CTF%20Arena-BE9BFC?style=for-the-badge&amp;labelColor=161322" alt="CTF Arena"></a>
</p>

Resolví diez ejercicios de SQL sobre el esquema de un departamento ficticio.

## Ejercicios

| Práctica | Objetivo | Archivo |
| --- | --- | --- |
| Usuarios | Consulta todos los registros de la tabla de usuarios. | [Ver](sql-police-department-1.sql) |
| Datos de la lista de correo | Muestra nombre, número de hijos y apellido. | [Ver](sql-police-department-2.sql) |
| Direcciones de correo | Muestra el correo electrónico y el nombre de cada entrada. | [Ver](sql-police-department-3.sql) |
| Nombres de usuario únicos | Devuelve los nombres de usuario sin duplicados. | [Ver](sql-police-department-4.sql) |
| Usuarios por apellido | Devuelve los usuarios ordenados por apellido ascendente. | [Ver](sql-police-department-5.sql) |
| Altas recientes | Ordena los registros por fecha de alta descendente. | [Ver](sql-police-department-6.sql) |
| Suscripciones y comentarios | Muestra la fecha de suscripción y el número de comentarios, de mayor a menor y sin duplicados. | [Ver](sql-police-department-7.sql) |
| Suscripciones con desempate | Ordena las fechas de suscripción de menor a mayor y, en empate, el número de comentarios de mayor a menor. | [Ver](sql-police-department-8.sql) |
| Tres registros | Ordena por número de hijos y fecha de alta, ambos en orden ascendente, y devuelve tres filas. | [Ver](sql-police-department-9.sql) |
| Veinte altas | Devuelve veinte combinaciones distintas de apellido, alta y cambios de contraseña. Ordena por alta y, en empate, por número de cambios, ambos descendentes. | [Ver](sql-police-department-10.sql) |

## Pasos

1. Identifico las columnas y la tabla del ejercicio.
2. Aplico las condiciones y el orden que pide el enunciado.
3. Compruebo duplicados, desempates y límites de filas cuando corresponda.

**Herramientas.** Motor SQL con el esquema del reto.

## Código

```sql
SELECT DISTINCT Surname, Joined, PasswordChanges
FROM mailing_list
ORDER BY Joined DESC, PasswordChanges DESC
LIMIT 20;
```

Los enunciados y los datos pertenecen a la plataforma del reto. Las consultas requieren su esquema.

## Licencia

Consulta [LICENSE](LICENSE).
