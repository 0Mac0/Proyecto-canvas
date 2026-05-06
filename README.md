# 🍎 App Distribuidora de Alimentos – Prototipo no funcional

**Semana 7 – Actividad grupal**  
**Objetivo**: Construir un prototipo no funcional de aplicación móvil para una distribuidora de alimentos, incluyendo autenticación con Gmail, cálculo de envío por kilómetro, monitoreo de temperatura de cadena de frío, gestión de productos y seguimiento de despacho.

---

## 📌 Índice

- [Modelo Canvas de negocio](#modelo-canvas-de-negocio)
- [Prototipo no funcional](#prototipo-no-funcional)
  - [1. Pantalla de inicio de sesión (credenciales Gmail)](#1-pantalla-de-inicio-de-sesión)
  - [2. Monitoreo de temperatura con alarma](#2-monitoreo-de-temperatura)
  - [3. Cálculo del valor a pagar por transporte](#3-cálculo-del-valor-de-transporte)
  - [4. Agregar productos al carrito](#4-agregar-productos)
  - [5. Ver estado del despacho](#5-ver-estado-del-despacho)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Conclusión del prototipo](#conclusión-del-prototipo)

---

## 🧠 Modelo Canvas de negocio

El modelo Canvas completo para esta aplicación se encuentra en el archivo:  
📄 **[CANVAS - APP Despachos.pdf](./CANVAS%20-%20APP%20Despachos.pdf)**  

Allí se detallan los 9 módulos: segmentos de clientes, propuesta de valor, canales, relación con clientes, fuentes de ingreso, recursos clave, actividades clave, socios clave y estructura de costos.

---

## 📱 Prototipo no funcional

El prototipo consta de **5 pantallas** (wireframes de baja fidelidad) que representan visualmente las funcionalidades exigidas. **No contiene código funcional**, solo la interfaz y los elementos de navegación.

### 1. Pantalla de inicio de sesión

![Pantalla de inicio de sesion](./IMAGENES/Pantalla%20de%20inicio%20de%20sesion.png)

- **Elementos incluidos**:
  - Botón *"Iniciar con Gmail"* (autenticación OAuth).
  - Campos de ejemplo para usuario y contraseña (mockup).
  - Enlace *"¿Olvidaste tu contraseña?"*.
- **Cumple con**: Credenciales de usuario.

### 2. Monitoreo de temperatura

![Monitoreo de temperatura](./IMAGENES/Monitoreo%20de%20temperatura.png)

- **Elementos incluidos**:
  - Termómetro visual con temperatura actual (-8°C).
  - Alarma destacada en rojo cuando se supera el límite (ejemplo: límite -10°C).
  - Mensaje claro: *"Temperatura supera el límite"*.
- **Cumple con**: Monitoreo de temperatura y emisión de alarma.

### 3. Cálculo del valor a pagar por transporte

![Calculo de valor a pagar por transporte](./IMAGENES/Calculo%20de%20valor%20a%20pagar%20por%20transporte.png)

- **Elementos incluidos**:
  - Campo *"Total de compra ($)"*.
  - Campo *"Kilómetros a recorrer"*.
  - Botón *"Calcular envío"*.
  - Resultado mostrado en verde con la tarifa calculada según reglas:
    - ≥ $50.000 → envío gratis
    - $25.000 – $49.999 → $150/km
    - < $25.000 → $300/km
- **Cumple con**: Cálculo de valor a pagar por transporte.

### 4. Agregar productos

![Agregar productos](./IMAGENES/Agregar%20productos.png)

- **Elementos incluidos**:
  - Lista de productos (nombre, precio, botón *"+ Agregar"*).
  - Ícono de carrito de compras con contador (3 items).
- **Cumple con**: Agregar productos.

### 5. Ver estado del despacho

![Ver estado del despacho](./IMAGENES/Ver%20estado%20del%20despacho.png)

- **Elementos incluidos**:
  - Barra de progreso (75% completado → *"En camino"*).
  - Lista de hitos: Pedido recibido, Preparando, En camino, Entregado (resaltados los completados).
  - Tiempo estimado restante.
- **Cumple con**: Ver estado de despacho.

---

## ✅ Conclusión del prototipo

Este prototipo no funcional cumple con todos los requisitos del caso: permite visualizar el inicio de sesión con Gmail, el monitoreo de temperatura con alarma, el cálculo dinámico del costo de envío según las reglas de negocio, la adición de productos al carrito y el seguimiento del estado del despacho. Aunque no tiene lógica de programación, las pantallas representan fielmente los flujos de trabajo requeridos y sirven como guía para un desarrollo futuro. La documentación en GitHub, con el modelo Canvas en PDF y las imágenes organizadas, facilita la comprensión del proyecto y cumple con los criterios de evaluación de la actividad.

---


