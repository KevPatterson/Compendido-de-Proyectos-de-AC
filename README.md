<div align="center">

# 🖥️ Compendio de Proyectos de Arquitectura de Computadoras

### Ejercicios y proyectos en lenguaje ensamblador

[![Assembly](https://img.shields.io/badge/Assembly-x86-6E4C13?style=for-the-badge)](https://flatassembler.net/)
[![FASM](https://img.shields.io/badge/FASM-Flat%20Assembler-2F81F7?style=for-the-badge)](https://flatassembler.net/)
[![QEMU](https://img.shields.io/badge/QEMU-Emulación-FF6600?style=for-the-badge)](https://www.qemu.org/)

**Colección de prácticas académicas para explorar conceptos de arquitectura de computadoras mediante programas en ensamblador y su ejecución en un entorno emulado.**

</div>

---

## Descripción

Este repositorio reúne ejercicios y proyectos desarrollados en lenguaje ensamblador durante el estudio de Arquitectura de Computadoras. Las prácticas trabajan con instrucciones, interacción con dispositivos, representación gráfica y lógica de programas de bajo nivel.

## Proyectos destacados

<table width="100%">
<tr>
<td width="50%" valign="top">

### 🎹 Piano digital
Prácticas de interacción y generación de notas mediante teclado.

### 🚦 Barra de progreso multicolor
Representación visual de estados y colores.

### ♟️ Movimiento de piezas
Ejercicios de lógica para movimientos de piezas de ajedrez.

</td>
<td width="50%" valign="top">

### 🛎️ Alarmas y temporizadores
Prácticas relacionadas con temporización e interrupciones.

### 🪖 Simulación de tanque
Proyecto de simulación e interacción con controles.

### 🧩 Otros ejercicios
Rutinas de teclado, gráficos, caracteres y operaciones de bajo nivel.

</td>
</tr>
</table>

## Herramientas

- **FASM (Flat Assembler):** ensamblador utilizado para escribir y generar binarios.
- **QEMU:** emulador utilizado para probar los programas compilados.

## 🚀 Preparación del entorno

1. Instala [Flat Assembler](https://flatassembler.net/).
2. Instala [QEMU](https://www.qemu.org/).
3. Clona el repositorio:

~~~bash
git clone https://github.com/KevPatterson/Compendido-de-Proyectos-de-AC.git
cd Compendido-de-Proyectos-de-AC
~~~

## Compilación y ejecución

1. Selecciona el archivo .asm correspondiente al ejercicio.
2. Ábrelo con FASM.
3. Ensambla el programa como binario o imagen según el ejercicio.
4. Ejecuta la imagen compatible en QEMU.

Ejemplo de ejecución de una imagen de disquete:

~~~bash
qemu-system-i386 -fda nombre-del-archivo.img
~~~

El nombre y el formato del archivo generado dependen de cada proyecto. No todos los ejercicios utilizan necesariamente el mismo método de arranque.

## Organización

Los ejercicios están agrupados en carpetas por práctica o grupo. El repositorio incluye archivos fuente .asm y, en algunos casos, binarios generados.

## Propósito

Este compendio tiene un propósito académico y experimental: practicar programación de bajo nivel, comprender la interacción con la arquitectura x86 y observar el comportamiento del código en un entorno emulado.

---

<div align="center">

Desarrollado por **[Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)**

[Explorar el repositorio](https://github.com/KevPatterson/Compendido-de-Proyectos-de-AC)

</div>
