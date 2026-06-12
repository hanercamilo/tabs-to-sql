# TabsToSQL

<div align="center">

![TabsToSQL Logo](./favicons/createSQL-96.png)

**Convierte datos tabulares a scripts SQL de forma instantánea. Editor interactivo con vista previa, detección automática de tipos de datos y generación de sentencias INSERT, CREATE TABLE y más.**

[![TypeScript](https://img.shields.io/badge/TypeScript-007AC5?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)

</div>

---

## Tabla de Contenidos

- [¿Qué es TabsToSQL?](#qué-es-tabstosql)
- [Características Principales](#características-principales)
- [Tecnologías Utilizadas](#tecnologías-utilizadas)
- [Cómo Empezar](#cómo-empezar)
- [Casos de Uso](#casos-de-uso)

---

## ¿Qué es TabsToSQL?

**TabsToSQL** es una aplicación web moderna que transforma datos tabulares (CSV, delimitados por tabulaciones, hojas de cálculo) en scripts SQL listos para usar. Con un editor interactivo, detección automática de tipos de datos y opciones avanzadas de generación SQL, simplifica el proceso de migración de datos y la creación de tablas sin necesidad de herramientas complejas.

Pega tus datos, edita si es necesario, personaliza la tabla SQL y descarga el script en segundos.

---

## Características Principales

📋 **Pegado Inteligente de Datos** - Importa datos desde Excel, CSV o cualquier fuente tabulada con un simple Ctrl+V

🎯 **Detección Automática de Tipos** - Identifica automáticamente INT, VARCHAR, DECIMAL, DATE, DATETIME, BOOLEAN y TEXT

✏️ **Editor Interactivo** - Edita celdas, cambia nombres de columnas, modifica tipos de datos al vuelo

🔧 **Opciones Avanzadas de SQL** - Configura tablas temporales, DROP TABLE automático, inserts por lotes y más

📊 **Vista Previa en Vivo** - Ve el SQL generado en tiempo real mientras editas

💾 **Descargar o Copiar** - Exporta tu script SQL directamente o cópialo al portapapeles

🎨 **Interfaz Moderna** - Diseño limpio y responsive con TailwindCSS y componentes intuitivos

⚡ **Sin Dependencias Externas** - Corre completamente en el navegador, sin servidor necesario

---

## Tecnologías Utilizadas

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-007AC5?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Lucide Icons](https://img.shields.io/badge/Lucide-FF6B6B?style=flat-square&logo=lucide&logoColor=white)

</div>

- **Frontend:** React + TypeScript
- **Build Tool:** Vite (desarrollo rápido y bundling optimizado)
- **Estilos:** Tailwind CSS (utilidades CSS, diseño responsive)
- **Iconos:** Lucide React
- **Linting:** ESLint

---

## Cómo Empezar

### 1. **Clonar el repositorio e instalar dependencias:**

```bash
git clone https://github.com/tuusuario/TabsToSQL.git
cd TabsToSQL/project
npm install
```

### 2. **Iniciar el servidor de desarrollo:**

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`

### 3. **Usar TabsToSQL:**

1. **Pega tus datos** en el área de entrada (desde Excel, CSV, etc.)
2. **Edita los datos** si es necesario usando el editor interactivo
3. **Personaliza la tabla** - Cambia el nombre, tipos de datos, opciones SQL
4. **Descarga o copia** el script SQL generado
5. **Ejecuta** el SQL en tu base de datos

### Construcción para Producción

```bash
npm run build
npm run preview  # Vista previa de la versión compilada
```

---

## Casos de Uso

### 👨‍💻 Desarrolladores Backend

- Migra datos de hojas de cálculo a bases de datos rápidamente
- Genera scripts INSERT masivos sin escribir SQL manual
- Crea tablas con tipos de datos correctos automáticamente

### 📊 Analistas de Datos

- Convierte reportes de Excel a formato SQL
- Importa datos CSV a PostgreSQL, MySQL o cualquier DB SQL
- Normaliza y estructura datos antes de cargarlos

### 🗄️ Administradores de Base de Datos

- Automatiza la creación de tablas desde datos de origen
- Genera scripts reproducibles y versionables
- Evita errores manuales en migraciones de datos

### 🚀 DevOps & Data Engineers

- Integra TabsToSQL en pipelines de ETL
- Convierte fuentes de datos variadas a SQL listo para producción
- Automatiza la preparación de datos para carga masiva

---

<div align="center">

**Desarrollado con ❤️**

*TabsToSQL - Convierte datos, no problemas.*

[![GitHub](https://img.shields.io/badge/GitHub-View%20Repo-181717?style=for-the-badge&logo=github)](https://github.com/tuusuario/TabsToSQL) •
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/tuusuario)

</div>
