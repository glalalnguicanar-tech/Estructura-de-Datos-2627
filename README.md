# Estructura-de-Datos-2627
G# Agenda Telefónica en C# - Práctica #01 (Estructura de Datos)

Aplicación de consola desarrollada en **C# (.NET)** para la asignatura **Estructura de Datos (UEA-L-UFB-032)** de la carrera de **Tecnologías de la Información** de la **Universidad Estatal Amazónica (UEA)**.

## Descripción del proyecto

El sistema permite gestionar una agenda telefónica aplicando los fundamentos de la Unidad I (*Tipos de datos*):

* **Tipos primitivos y conversiones:** Uso de `int`, `double`, `char`, `string` y `bool`, con validaciones y conversión explícita (`(double)`) para estadísticas.
* **Estructuras de datos:** Implementación de registros (`struct DatosContacto`), vectores unidimensionales (`Contacto[]`) y matrices bidimensionales (`int[3, 2]`) sin sustituirlos por colecciones dinámicas.
* **Programación Orientada a Objetos:** Dos clases (`Contacto` y `AgendaTelefonica`) con atributos encapsulados y propiedades controladas.
* **Control de errores:** Validación de entradas en consola y manejo de excepciones (`try-catch`).

## Requisitos para ejecutar

* [.NET SDK 8.0](https://dotnet.microsoft.com/download) (o .NET 6.0 / 7.0) instalado.
* Terminal o entorno de desarrollo (Visual Studio / Visual Studio Code).

## Instrucciones de ejecución

1. Clonar este repositorio:

   ```bash
   git clone <URL_DE_TU_REPOSITORIO>
   cd <NOMBRE_DE_LA_CARPETA>
   ```
2. Crear el proyecto de consola (si solo se descargó `Program.cs`) o ejecutar directamente dentro de la carpeta del proyecto:

   ```bash
   dotnet run
   ```
3. Seguir las opciones del menú interactivo en consola:
   * `1`: Registrar nuevo contacto (incluye validación de 10 dígitos telefónicos, correo, categoría, edad y favorito).
   * `2`: Visualizar todos los contactos registrados.
   * `3`: Consultar contactos por nombre o categoría.
   * `4`: Mostrar reporte de resumen matricial (categorías $\times$ condición de favorito).
   * `5`: Salir del sistema.