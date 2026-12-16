<div align="center">

<img src="favicon.svg" alt="NiAnd Labs" width="64" height="70" />

# 🗂️ Gestión Documental Multiorganización — Demo

**Carpetas y documentos con traza y visores en vivo; expedientes y tabla de retención cuando hacen falta**

Laboratorio de software de **NiAnd Labs S.A.S.**

[![Pages](https://github.com/AndreZzRg/niand-gestion-documental-demo/actions/workflows/pages.yml/badge.svg)](https://github.com/AndreZzRg/niand-gestion-documental-demo/actions/workflows/pages.yml)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-4338CA)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF)](https://vite.dev)

### [▶ Abrir la demo](https://andrezzrg.github.io/niand-gestion-documental-demo/)

</div>

---

> [!IMPORTANT]
> **Proyecto de laboratorio construido por NiAnd Labs para demostrar capacidad técnica.
> No corresponde a un cliente real.** El software no está certificado ni acredita por sí
> mismo el cumplimiento de ninguna norma de archivo, transparencia o protección de datos.

## Qué es

La **demo pública** de un sistema de gestión documental para varias organizaciones. Corre
por completo en el navegador: los datos son ficticios y viven solo en tu equipo, y el
botón «Restablecer» los devuelve a su estado inicial.

- En **modo simple** el archivo es un explorador de **carpetas y documentos**: se sube, se
  ordena, se mueve y se descarga como en el equipo propio.
- En **modo completo** se suman series y subseries, tabla de retención documental (TRD),
  expedientes con ciclo de vida, tipos documentales y dependencias.

Cada documento se previsualiza sin descargarlo, cada versión lleva su huella SHA-256 y
cada documento tiene su **traza** —quién lo consultó, lo descargó, lo movió o lo cambió—.

## Cómo entrar

Abre la demo y elige un perfil. Cada rol (superadministrador, administrador, gestor,
colaborador o consulta) ve y puede hacer cosas distintas. No hay contraseñas: nada sale de
tu navegador.

## Sobre este repositorio

Contiene **solo el sitio ya compilado**, que GitHub Pages publica automáticamente en cada
`push` a `main`. El código fuente completo y la versión con servidor, base de datos y
archivos en disco se mantienen en un repositorio privado aparte.
