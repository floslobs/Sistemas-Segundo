🌼 Manzanilla | Sistema de Gestión de Empleados

<div align="center">"C#" (https://img.shields.io/badge/C%23-.NET-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
"Windows Forms" (https://img.shields.io/badge/Windows_Forms-Desktop_App-0078D4?style=for-the-badge&logo=windows&logoColor=white)
"SQL Server" (https://img.shields.io/badge/SQL_Server-Base_de_datos-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
"Visual Studio" (https://img.shields.io/badge/Visual_Studio-IDE-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

</div>🌱 Sobre el proyecto

Manzanilla es una aplicación de escritorio desarrollada para facilitar la administración de empleados y el seguimiento de sus horas de trabajo y pagos.

El sistema permite registrar y mantener los datos de los empleados, consultar su información, gestionar su estado de actividad y realizar operaciones relacionadas con las horas trabajadas y las liquidaciones.

El proyecto fue desarrollado en C# utilizando Windows Forms, con persistencia de datos mediante SQL Server. Su organización separa las responsabilidades de la interfaz, el acceso a datos y la lógica del sistema.

---

🖥️ Interfaz de la aplicación

1. Pantalla de inicio

Al iniciar Manzanilla se presenta una pantalla de bienvenida con la identidad visual del sistema y dos opciones:

- ENTRAR: permite acceder al módulo principal de gestión.
- SALIR: cierra la aplicación.

<div align="center">"Pantalla de inicio de Manzanilla" (./imagenes/pantalla-inicio.png)

</div>2. Pantalla principal: Empleados

Al presionar ENTRAR, se abre el módulo de Empleados. Desde esta pantalla se puede consultar el listado y trabajar con los datos de cada persona.

Entre los datos que contempla el formulario se encuentran fecha, nombre y apellido, DNI, teléfono, estado activo y precio por hora.

<div align="center">"Pantalla de gestión de empleados" (./imagenes/pantalla-empleados.png)

</div>---

⚙️ Funcionalidades

Gestión de empleados

- Visualización y búsqueda de empleados.
- Alta de nuevos registros.
- Edición de datos existentes.
- Eliminación de registros.
- Identificación de empleados activos e inactivos.

Horas de trabajo

- Registro y carga de horas trabajadas.
- Gestión de horarios de ingreso y salida.
- Consideración de horas de descanso.
- Registro de situaciones como feriados o domingos.

Pagos

- Acceso al módulo de pagos.
- Cálculo de importes a partir de las horas y el precio por hora.
- Consulta de información relacionada con las liquidaciones.

Historial y resumen

- Consulta del historial de empleados inactivos.
- Visualización de resúmenes de información.
- Acceso a los distintos módulos desde la pantalla de gestión.

---

🧱 Organización del proyecto

El proyecto está organizado en capas para separar las responsabilidades:

Capa / carpeta| Responsabilidad
"FE"| Formularios e interfaz gráfica.
"BE"| Clases y entidades que representan los datos.
"DAL"| Acceso a datos y comunicación con la base de datos.
"Val"| Validaciones de datos de entrada.
"Recursos"| Imágenes y recursos visuales.

Esta organización permite mantener separado el código de la interfaz, las entidades y las operaciones de persistencia.

---

🛠️ Tecnologías y herramientas

<div align="center">"C#" (https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
".NET" (https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
"Windows Forms" (https://img.shields.io/badge/Windows_Forms-0078D4?style=for-the-badge&logo=windows&logoColor=white)
"SQL Server" (https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
"Visual Studio" (https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)
"Git" (https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
"GitHub" (https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

</div>---

▶️ Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Abrir la solución "EManzanilla.sln" con Visual Studio.
3. Verificar la configuración de conexión a SQL Server en "App.config".
4. Comprobar que la base de datos esté creada y que la cadena de conexión apunte a la instancia correspondiente.
5. Restaurar los paquetes NuGet si Visual Studio lo solicita.
6. Compilar y ejecutar el proyecto.

«Importante: para ejecutar correctamente la aplicación es necesario contar con una instancia de SQL Server disponible y configurar la conexión a la base de datos.»

---

📚 Aprendizajes y conceptos aplicados

Durante el desarrollo de Manzanilla se pusieron en práctica conceptos de:

- Programación orientada a objetos con C#.
- Desarrollo de interfaces gráficas con Windows Forms.
- Separación de responsabilidades mediante capas.
- Acceso y persistencia de datos con SQL Server.
- Operaciones de alta, consulta, modificación y eliminación de registros.
- Validación de datos.
- Organización de formularios y navegación entre módulos.
- Gestión de horas trabajadas y cálculos relacionados con pagos.

---

💡 Reflexión final

Manzanilla fue una oportunidad para integrar distintos conocimientos de programación en una aplicación de escritorio con una finalidad concreta: organizar información de empleados y facilitar tareas de gestión.

El proyecto permitió trabajar no solo en la interfaz gráfica, sino también en la lógica de negocio, la conexión con la base de datos y la organización del código en diferentes capas.

<div align="center">🌼 De los formularios a una solución de gestión.

Analizar, desarrollar, probar y seguir aprendiendo.

</div>
