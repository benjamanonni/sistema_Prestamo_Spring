# Loan Management System | Java & Spring Boot

> **English overview:** A learning project focused on object-oriented domain modeling, loan management business rules and relational persistence with Spring Data JPA and MySQL. This is the third iteration of a system previously implemented in memory and with JDBC. The current documentation describes a non-web Spring Boot application, not a REST API.

[Version 1 — In-memory domain model](https://github.com/benjamanonni/sistema-prestamo-base) · [Version 2 — MySQL and JDBC](https://github.com/benjamanonni/sistema-prestamo-mysql)

Tercera versión de un sistema de gestión de préstamos desarrollada en Java con Spring Boot, enfocada en mejorar la arquitectura del proyecto, el modelado del dominio y la persistencia mediante JPA/Hibernate.

## Descripción

Este proyecto representa una evolución de un sistema de préstamos previamente desarrollado en versiones sin persistencia y luego con MySQL + JDBC.  
En esta etapa, el sistema fue reorganizado utilizando Spring Boot, Spring Data JPA y una separación más clara entre dominio, datos y servicios.

El objetivo principal fue aplicar conceptos de programación orientada a objetos, arquitectura en capas, relaciones entre entidades y reglas de negocio reales sobre usuarios, recursos, préstamos y sanciones.

## Funcionalidades

- Gestión de usuarios
- Gestión de recursos
- Gestión de préstamos
- Gestión de sanciones
- Validación de límites por tipo de usuario
- Restricción de recursos según tipo de usuario
- Registro de devoluciones
- Identificación de préstamos vencidos
- Consulta de historial por recurso
- Persistencia con Spring Data JPA

## Tecnologías utilizadas

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Lombok
- Maven
- Logback

## Estructura del proyecto

- `DOMINIO`: entidades y enums del sistema
- `DATOS`: repositorios JPA
- `SERVICIO`: lógica de negocio
- `DemoApplication.java`: punto de entrada de la aplicación
- `application.properties`: configuración principal
- `logback-spring.xml`: configuración de logs

## Configuración principal

En `application.properties` se utilizan configuraciones como:

- `spring.jpa.hibernate.ddl-auto=none`
- `spring.jpa.show-sql=true`
- `spring.main.web-application-type=none`

### Significado

- `ddl-auto=none`: evita que Hibernate modifique automáticamente la base de datos
- `show-sql=true`: muestra las consultas generadas
- `web-application-type=none`: ejecuta la aplicación en modo consola, sin levantar servidor web

## Conceptos aplicados

- Programación orientada a objetos
- Arquitectura en capas
- Inyección de dependencias
- Persistencia con JPA/Hibernate
- Relaciones entre entidades (`@ManyToOne`, `@JoinColumn`)
- Repositorios con `JpaRepository`
- Servicios con `@Service`
- Validaciones con `@NotNull`, `@NotBlank`, `@Email`
- Transacciones de modificación con `@Transactional`
- Consultas derivadas de Spring Data JPA

## Aprendizajes clave

Durante el desarrollo de esta versión se trabajó especialmente en:

- entender la diferencia entre trabajar con objetos en JPA y trabajar con claves manuales en JDBC
- mapear entidades y relaciones hacia tablas de MySQL
- reemplazar acceso manual con JDBC por repositorios basados en JPA
- desacoplar mejor la lógica de negocio del acceso a datos
- comprender el rol de `@Service`, `@Autowired`, `@Modifying` y `@Transactional`
- optimizar consultas evitando filtros innecesarios en memoria

## Cambios respecto a versiones anteriores

Esta versión forma parte de una evolución en tres etapas:

1. **Sin MySQL**: modelado del dominio y lógica de negocio en memoria
2. **Con MySQL + JDBC**: persistencia relacional manual mediante DAOs
3. **Con Spring Boot + JPA**: reorganización del sistema con repositorios, entidades relacionadas y servicios

## Posibles mejoras
- Incorporar controladores REST
- Exponer el sistema como API web

## Estado del proyecto

Proyecto de práctica en desarrollo, conservado como tercera versión evolutiva del sistema. La ejecución integral y la finalización de la interfaz de consola están pendientes.

## Autor

Proyecto desarrollado como práctica de aprendizaje en Ingeniería en Sistemas.

## Arquitectura conceptual

```mermaid
flowchart TD
    A["Aplicación Spring Boot"] --> B["SERVICIO: reglas de negocio"]
    B --> C["DOMINIO: entidades y enums"]
    B --> D["DATOS: repositorios JPA"]
    D --> E["MySQL"]
```

## Reproducibilidad y alcance

La configuración documentada utiliza `ddl-auto=none`, por lo que se requiere un esquema de base de datos compatible antes de ejecutar. Utilizar una base local de prueba y credenciales propias; no publicar contraseñas ni datos reales.

El proyecto Maven está en `demo/` y declara Java 21 y Spring Boot 4.0.5. Configurar las variables de entorno `DB_URL`, `DB_USERNAME` y `DB_PASSWORD` con una base MySQL local de prueba. Desde `demo/`, ejecutar `mvn spring-boot:run` con Maven instalado. El esquema de base de datos y el arranque desde un clon limpio aún requieren verificación. La descripción funcional y el diagrama se basan en la documentación existente; no representan una ejecución ni una auditoría completa del código.


## Mantenimiento técnico

Se incorporaron transacciones para registrar y devolver préstamos, validación de vencimiento futuro, comparación de usuarios por legajo, y correcciones de mapeo JPA. El arranque ya no ejecuta una búsqueda fija de un recurso que podría no existir. Estas mejoras fueron implementadas con asistencia de IA y revisadas estáticamente; la compilación y el empaquetado se verificaron en CI; aún falta ejecutar las pruebas de contexto y validar el esquema MySQL. La aplicación sigue siendo un ejercicio de servicios de dominio: no tiene menú interactivo completo ni API REST.

## Verificación automatizada

[GitHub Actions — ejecución exitosa](https://github.com/benjamanonni/sistema_Prestamo_Spring/actions/runs/47595342793): Java 21, `mvn -B -DskipTests package` completado correctamente. No se ejecutaron pruebas de integración ni se levantó MySQL.
