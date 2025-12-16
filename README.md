# 🌡️ Monitoreo de Temperatura y Humedad Ambiental (DHT11-Monitor)

Este proyecto es una solución completa para el monitoreo en tiempo real de temperatura y humedad ambiental. Combina la recolección de datos por hardware con un sensor DHT11 conectado a una placa Arduino, y una robusta aplicación de escritorio desarrollada en Java para la visualización, registro y análisis de la información.

## ✨ Características Principales

* **Monitoreo en Tiempo Real**: Muestra la temperatura y la humedad en tiempo real, recibiendo datos del sensor DHT11 a través de la comunicación serial.
* **Visualización Gráfica**: La interfaz incluye un panel gráfico que traza los valores de temperatura (°C) y humedad (%) en tiempo real, con líneas de colores para una fácil diferenciación.
* **Control de Actuadores**: Permite al usuario controlar un LED (como actuador de prueba) conectado al pin 13 del Arduino directamente desde la aplicación de escritorio.
* **Registro de Eventos (Log)**: Un panel de registro captura y muestra el estado de la conexión, los datos recibidos y los mensajes de error del sensor.
* **Manejo de Conexiones**: Lógica implementada para la reconexión automática en caso de que se pierda la comunicación con la placa Arduino.
* **Exportación de Datos**: Permite exportar el historial de datos de los sensores a un archivo CSV para su posterior análisis o registro.

## 💻 Componentes y Tecnologías

| Componente | Descripción | Tecnología |
| :--- | :--- | :--- |
| **Backend (Desktop)** | Aplicación de escritorio para la visualización y control. | **Java (JDK 8+)**, **Swing** |
| **Comunicación** | Envío de datos entre la aplicación y el hardware. | **Comunicación Serial**, Librería `jSerialComm` o `RXTXcomm` |
| **Hardware** | Recolección de datos ambientales. | **Arduino UNO** (o compatible), **Sensor DHT11** |
| **Gráficos** | Representación visual de los datos históricos. | Librería de gráficos para Java. |

## 🛠️ Requisitos del Proyecto

### 1. Hardware

* Placa Arduino (ej. Arduino UNO).
* Sensor de Temperatura y Humedad DHT11.
* LED y Resistencia de 220 Ohm (para la función de control).
* Cables de conexión y Cable USB para la PC.

### 2. Software (Java)

* **JDK (Java Development Kit)**: Versión 8 o superior.
* **IDE**: NetBeans, Eclipse, o IntelliJ (recomendado).
* **Librería Serial**: Se requiere una librería de comunicación serial de Java (`RXTXcomm` o `jSerialComm`).

### 3. Software (Arduino)

* **Arduino IDE**.
* Librería `DHT sensor library` (se instala desde el Gestor de Librerías del IDE).

## 📂 Estructura del Proyecto

El repositorio está organizado en dos secciones principales:

| Ruta | Descripción | Archivos Clave |
| :--- | :--- | :--- |
| `Arduino/` | Contiene el código fuente que se carga en la placa Arduino. | **`SensorHumedadTemeraturaArduino.ino`** |
| `src/main/java/` | Contiene el código fuente de la aplicación de escritorio en Java. | `Main.java`, `Controlador.java` |

---

### 💡 Código Fuente de Arduino

El código encargado de interactuar directamente con el sensor DHT11 y la comunicación serial se encuentra en:

[`SensorHumedadTemeraturaArduino.ino`](https://github.com/Karnyxel/test/blob/main/Arduino/SensorHumedadTemeraturaArduino/SensorHumedadTemeraturaArduino.ino)

Este *sketch* realiza las siguientes funciones:

1.  Inicializa la comunicación serial a **9600 baudios**.
2.  Configura el pin del LED (Pin 13).
3.  Lee periódicamente los valores de temperatura y humedad del DHT11.
4.  Formatea y envía los datos (humedad y temperatura) por el puerto serial a la aplicación Java.
5.  Recibe comandos de la aplicación Java para encender o apagar el LED.

---

## 🚀 Instrucciones de Uso

### 1. Configuración del Hardware (Arduino)

1.  Abre el archivo [`SensorHumedadTemeraturaArduino.ino`](https://github.com/Karnyxel/test/blob/main/Arduino/SensorHumedadTemeraturaArduino/SensorHumedadTemeraturaArduino.ino) en el Arduino IDE.
2.  Asegúrate de tener instalada la librería **`DHT sensor library`**.
3.  Conecta tu Arduino y el circuito (DHT11, LED) a tu computadora.
4.  Sube el código a la placa.

### 2. Ejecución de la Aplicación Java

1.  Abre el proyecto en tu IDE de Java (NetBeans, etc.).
2.  **Ajusta el Puerto Serial**: Edita la variable `PUERTO_ARDUINO` en la clase `Controlador.java` para que coincida con el puerto al que está conectado tu Arduino (ej. `COM5` en Windows o `/dev/ttyUSB0` en Linux/Mac).
3.  Ejecuta la clase principal (`Main.java`).
4.  Utiliza la interfaz para iniciar, detener el monitoreo, exportar datos o controlar el LED.

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Si deseas mejorar el proyecto, considera abrir un *Issue* o enviar un *Pull Request*.

## 📄 Licencia

Este proyecto está bajo la Licencia **MIT**. Consulta el archivo [`LICENSE`](./LICENSE) para más detalles.