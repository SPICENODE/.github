<div align="center">

<img src="./banner-animado.svg" alt="SPICENODE: entiende tu proyecto sin ejecutarlo" width="100%">

### Sube un ZIP. Mira cómo está construido. Descubre qué mejorar.

[![Probar SPICENODE](https://img.shields.io/badge/Probar_SPICENODE-dc2e45?style=for-the-badge)](https://spicenode.tech/)

![TypeScript](https://img.shields.io/badge/TypeScript-191617?style=flat-square&logo=typescript)
![React](https://img.shields.io/badge/React-191617?style=flat-square&logo=react)
![NestJS](https://img.shields.io/badge/NestJS-191617?style=flat-square&logo=nestjs&logoColor=E0234E)
![Python](https://img.shields.io/badge/Python-191617?style=flat-square&logo=python)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-191617?style=flat-square&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-191617?style=flat-square&logo=docker)

</div>

---

## Qué es

**SPICENODE** es una plataforma de análisis estático para proyectos web. Subes tu
código comprimido y obtienes su estructura, sus dependencias y recomendaciones de
mejora con evidencia. El código **se lee, nunca se ejecuta**.

Es nuestro Proyecto Final de Grado.

## Qué hace

| | |
| --- | --- |
| 🕸️ **Mapa de dependencias** | Grafo de imports, ciclos e impacto entre archivos |
| 🔍 **Calidad del código** | Reglas con evidencia: complejidad, longitud, anidamiento |
| 📐 **Arquitectura** | Medición de arquitectura hexagonal |
| 🔎 **SEO estático** | Revisión del HTML disponible en el proyecto |
| 📊 **Informes y comparación** | Resumen del análisis y diferencias entre ejecuciones |
| 🔐 **Privado por diseño** | Cada cuenta ve solo sus proyectos, con sesiones revocables |

Analiza **JavaScript y TypeScript** (`.js` `.jsx` `.mjs` `.cjs` `.ts` `.tsx`).

## Cómo funciona

```mermaid
flowchart LR
    U([Tu ZIP]) --> W[Web · React]
    W --> A[API · NestJS]
    A --> D[(PostgreSQL)]
    D --> K[Worker · Node.js]
    K --> P[Motor · Python]
    P --> R([Grafo, hallazgos y cobertura])
```

La API encola el trabajo, un worker independiente lo reclama y el motor lo analiza
en un proceso aparte y con límites de tamaño, tiempo y memoria.

## Seguridad primero

- No se ejecutan instaladores, scripts, builds ni pruebas del código subido.
- ZIP de hasta 50 MiB, con límites de extracción contra archivos maliciosos.
- Almacenamiento privado y aislamiento por propietario.
- Resultados validados contra un contrato antes de guardarse.

## El equipo

<table align="center">
<tr>
<td align="center" width="280"><br><a href="https://github.com/Rotver"><img src="https://github.com/Rotver.png?size=160" width="80" alt="Avatar de Alejandro"><br><br><b>Alejandro</b></a><br><sub>Product Owner</sub><br><br><sub>Frontend y accesibilidad</sub><br><br></td>
<td align="center" width="280"><br><a href="https://github.com/Kilichi"><img src="https://github.com/Kilichi.png?size=160" width="80" alt="Avatar de Jose"><br><br><b>Jose</b></a><br><sub>Scrum Master</sub><br><br><sub>Motor de análisis e integración</sub><br><br></td>
<td align="center" width="280"><br><a href="https://github.com/IbaiHdez"><img src="https://github.com/IbaiHdez.png?size=160" width="80" alt="Avatar de Ibai"><br><br><b>Ibai</b></a><br><sub>Desarrollo</sub><br><br><sub>Backend y base de datos</sub><br><br></td>
</tr>
</table>

Trabajamos con Scrum: todos programamos, revisamos y probamos.

## Estado

En desarrollo activo. Las métricas de imágenes, la medición de rendimiento en
navegador y los módulos completos de seguridad aún no están disponibles.

## Hoja de ruta

> Esto **todavía no está disponible**: es hacia dónde queremos llevar SPICENODE.

| Previsto | Soporte |
| --- | --- |
| ⚛️ **Frameworks de interfaz** | React · Angular · Vue · Svelte |
| 🧭 **Frameworks fullstack** | Next.js · Nuxt |
| 🐍 **Más lenguajes** | Python · Java |
| 🖼️ **Más módulos** | Imágenes · rendimiento en navegador · seguridad completa |
