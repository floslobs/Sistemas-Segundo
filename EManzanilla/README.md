# 🌼 Manzanilla | Sistema de Gestión de Empleados

<div align="center">

![CSharp](https://img.shields.io/badge/C%23-Programaci%C3%B3n%20Orientada%20a%20Objetos-68217A?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-Windows%20Forms-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Bases%20de%20Datos-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-IDE-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

</div>

---

## 👩‍💻 Sobre el proyecto

Manzanilla es una aplicación de escritorio desarrollada para facilitar la administración de empleados, el registro de horas trabajadas y la gestión de pagos.

El sistema permite mantener organizada la información del personal, consultar sus datos, gestionar su estado de actividad y realizar operaciones relacionadas con las horas de trabajo y las liquidaciones.

Fue desarrollado en C# utilizando Windows Forms, con conexión a SQL Server para almacenar y administrar la información.

Este proyecto forma parte de los trabajos realizados durante el segundo año de la carrera de Analista en Sistemas y representa una aplicación práctica de los conocimientos adquiridos en programación orientada a objetos, bases de datos y arquitectura por capas.

---

## 🖥️ Interfaz gráfica

### 01. Pantalla de inicio

Al ejecutar Manzanilla se presenta una pantalla de bienvenida que permite ingresar al sistema o salir de la aplicación.

El diseño busca ofrecer un acceso sencillo y claro a las funcionalidades principales.

<div align="center">

![Pantalla de inicio de Manzanilla](./imagenes/pantalla-inicio.png)

*Pantalla de bienvenida del sistema Manzanilla.*

</div>

### 02. Pantalla principal: Gestión de empleados

Al presionar el botón **INGRESAR**, se accede al módulo de gestión de empleados.

Desde esta interfaz se puede visualizar y administrar la información del personal, incluyendo datos personales, contacto, estado y precio por hora.

<div align="center">

![Pantalla de gestión de empleados](./imagenes/pantalla-empleados.png)

*Interfaz principal de gestión de empleados.*

</div>

---

## ⚙️ Funcionalidades del sistema

### Gestión de empleados

- Alta de nuevos empleados.
- Consulta y visualización de registros.
- Modificación de información.
- Eliminación de registros.
- Identificación de empleados activos e inactivos.

### Registro de horas trabajadas

- Carga y administración de horas de trabajo.
- Registro de horarios de ingreso y salida.
- Consideración de descansos.
- Tratamiento de situaciones especiales, como domingos y feriados.

### Gestión de pagos

- Cálculo de importes según las horas trabajadas.
- Consideración del precio por hora.
- Consulta de información relacionada con las liquidaciones.

### Historial y consultas

- Consulta de empleados inactivos.
- Acceso a información histórica.
- Organización de los datos para facilitar su consulta.

---

## 🧱 Arquitectura del proyecto

Una de las características importantes de Manzanilla es su organización mediante una arquitectura por capas, que permite separar las responsabilidades y mantener el código organizado.

| Capa | Descripción |
|---|---|
| **FE** | Front End. Contiene los formularios y la interfaz gráfica con la que interactúa el usuario. |
| **BE** | Business Entity / lógica del negocio. Contiene las entidades y operaciones relacionadas con el sistema. |
| **DAL** | Data Access Layer. Se encarga del acceso y la comunicación con la base de datos. |
| **Val** | Validaciones de datos y controles de información ingresada. |

Esta separación facilita el mantenimiento, la reutilización del código y la organización de las distintas funcionalidades.

---

## 🚀 Conceptos aplicados

Durante el desarrollo del proyecto se pusieron en práctica diferentes conocimientos:

- Programación orientada a objetos.
- Creación y utilización de clases y objetos.
- Encapsulamiento y propiedades.
- Desarrollo de interfaces gráficas con Windows Forms.
- Manejo de eventos y controles.
- Conexión entre C# y SQL Server.
- Operaciones CRUD (Crear, Leer, Actualizar y Eliminar).
- Consultas SQL.
- Validaciones de datos.
- Manejo de excepciones.
- Arquitectura por capas.
- Separación de responsabilidades.
- Organización y mantenimiento de proyectos.

---

## 🛠️ Tecnologías y herramientas

<div align="center">

![CSharp](https://img.shields.io/badge/C%23-68217A?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

**Herramientas utilizadas:**

- C#.
- .NET.
- Windows Forms.
- SQL Server.
- ADO.NET.
- Visual Studio.
- SQL Server Management Studio (SSMS).
- Git y GitHub.

---

## 📂 Estructura del proyecto

```text
main/
│
└── EManzanilla/
    │
    ├── README.md
    │
    ├── imagenes/
    │   ├── pantalla-inicio.png
    │   └── pantalla-empleados.png
    │
    └── EManzanilla/
        ├── BE/
        ├── DAL/
        ├── FE/
        ├── Val/
        └── EManzanilla.sln
```

---

## ▶️ Cómo ejecutar el proyecto

Para ejecutar Manzanilla es necesario contar con un entorno compatible con aplicaciones de escritorio .NET.

1. Descargar o clonar el repositorio.
2. Abrir el archivo de solución `.sln` con Visual Studio.
3. Configurar la conexión a SQL Server.
4. Verificar que la base de datos esté disponible.
5. Restaurar los paquetes NuGet necesarios.
6. Compilar y ejecutar la aplicación.

**Requisitos:**

- Sistema operativo Windows.
- Visual Studio.
- SDK de .NET compatible con el proyecto.
- SQL Server.
- SQL Server Management Studio (para administrar la base de datos).

---

## 📚 Aprendizajes obtenidos

El desarrollo de Manzanilla me permitió integrar diferentes conocimientos adquiridos durante la carrera y aplicarlos en una aplicación de escritorio.

Trabajar con formularios, clases, bases de datos y arquitectura por capas me ayudó a comprender cómo se relacionan las distintas partes de un sistema y cómo organizar un proyecto de mayor complejidad.

También pude trabajar con funcionalidades que representan necesidades concretas de administración, como el control de empleados, las horas trabajadas y los pagos.

---

## 💡 Reflexión final

Manzanilla representa uno de los proyectos en los que pude llevar la programación orientada a objetos a una aplicación más completa y funcional.

A través de su desarrollo pude integrar C#, Windows Forms y SQL Server, trabajar con distintas capas y comprender la importancia de separar responsabilidades dentro de un sistema.

Más allá del resultado, fue una experiencia que me permitió seguir fortaleciendo mis habilidades como Analista en Sistemas y acercarme al desarrollo de soluciones tecnológicas aplicadas a situaciones reales.

<div align="center">

### 🌼 De los conceptos de programación a una aplicación de gestión.

**Analizar, diseñar, desarrollar y seguir creciendo.**

</div>
