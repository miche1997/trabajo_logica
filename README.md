#  Eat and Bite - Simulador de Pedidos

Bienvenido a **Eat and Bite**, una aplicación de consola desarrollada en Java que simula un sistema de gestión de cuentas, catálogo de productos saludables y pasarela de pago con billetera digital (*wallet*) y tarjeta de crédito.

Este proyecto fue desarrollado como parte de la entrega de la asignatura de Lógica de Programación.

---

##  Características del Programa

El sistema cuenta con un flujo completo de experiencia de usuario que incluye:
* **Gestión de Cuentas:** Permite el inicio de sesión seguro con un límite de 3 intentos o el registro de nuevos usuarios.
* **Manejo de Errores (Anticaídas):** Incorpora validación de tipos de datos en los menús para evitar que el programa se cierre inesperadamente ante entradas inválidas de caracteres.
* **Catálogo de Productos:** Despliega un menú dinámico de opciones saludables con sus respectivos precios.
* **Carrito de Compras:** Permite añadir múltiples productos calculando el total acumulado en tiempo real.
* **Módulo de Pago Completo:**
    * Validación de contraseña de seguridad.
    * Aplicación de cupones de descuento (10% en el primer pedido).
    * Redención de saldo a favor acumulado en la billetera virtual.
* **Facturación e Historial:** Emisión de un resumen de compra detallado, dirección de entrega, cálculo de gastos mensuales acumulados y estadísticas de cantidad de porciones adquiridas por producto.

---

##  Tecnologías Utilizadas

* **Lenguaje:** Java
* **Herramientas de Entrada/Salida:** `java.util.Scanner`
* **Estructuras de Datos:** `ArrayList` y Arreglos Unidimensionales (`int[]`, `String[]`)
* **Control de Flujo:** Estructuras condicionales (`if-else`, `switch-case`) y ciclos repetitivos (`while`, `for`)

---

##  Cómo Ejecutar el Proyecto

1. Asegúrate de tener instalado el **Java Development Kit (JDK)**.
2. Clona este repositorio en tu máquina local.
3. Abre la carpeta del proyecto en tu editor de código de preferencia (ej. VS Code o NetBeans).
4. Ejecuta la clase principal `App.java`.

---

##  Integrantes
* Michell
* Jean