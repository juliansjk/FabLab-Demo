# FabLab

[English](./README.en.md)

<img src="./public/icons/logo.svg" alt="Logo de FabLab" width="120">

FabLab es una demo para gestionar los trabajos de impresión de un laboratorio educativo. El equipo del laboratorio puede ver qué archivos corresponden a cada alumno, asignarles una impresora y llevar un registro de los trabajos completados.

**[Explorar la demo](https://fablabapp.netlify.app/)**

## Experiencia de uso

- **Panel de trabajos.** Cada trabajo tiene una tarjeta con su descripción, estado e impresora asignada. El buscador permite encontrarlo por título.
- **Asignación y seguimiento.** Desde la tarjeta se puede elegir entre tres impresoras y marcar el trabajo como completo o incompleto.
- **Vista por alumno.** Una tabla agrupa los archivos de cada alumno y permite actualizar su estado sin abrir las tarjetas una por una.
- **Archivo.** Los trabajos se pueden archivar, consultar en una vista separada y devolver al panel.

## Implementación

La aplicación está desarrollada con **React 18, JavaScript y CSS**. **React Router** conecta el panel, las fichas de los trabajos, la tabla por alumno y el archivo.

**Redux Toolkit** gestiona el estado compartido a partir de [datos de ejemplo](./src/database/data.json). Al cambiar el estado de un trabajo en la tabla, su tarjeta refleja el mismo cambio. La demo ofrece acceso como administrador o manager desde la pantalla de inicio.

## Créditos

Demo de la plataforma FabLab.
