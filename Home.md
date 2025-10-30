<p align="center">
  <img width="450" height="177" alt="image" src="https://github.com/user-attachments/assets/0f8c82ab-f28b-403f-8a24-c7b41b182b02" />
</p>

#  Proyecto ESP32 con Sensor HC-SR04 y MQTT

##  Descripción General
Este proyecto implementa la lectura del sensor ultrasónico **HC-SR04** en una **ESP32**, publicando periódicamente las lecturas de distancia a un tema **MQTT**.  
El código también incluye la configuración para controlar motores mediante pines definidos por preprocesador.

El sistema puede operar con un **sensor físico** o con una **función simulada** que genera valores aleatorios, lo que facilita pruebas sin hardware.

---

##  Estructura del Proyecto

```
/main/
├── main.ino
└── config.h
```

- `main.ino`: Contiene el código principal que gestiona la conexión WiFi, MQTT y lectura del sensor.
- `config.h`: Contiene las constantes y variables de configuración del proyecto.

---

##  Archivo `config.h`

```cpp
#ifndef CONFIG_H
#define CONFIG_H

// --- Pines de motores ---
#define ENA 14
#define IN1 27
#define IN2 26
#define IN3 25
#define IN4 2
#define ENB 3

// --- Pines del sensor HC-SR04 ---
#define TRIG_PIN 33
#define ECHO_PIN 32

// --- Configuración WiFi ---
#define WIFI_SSID "Prieto Hotspot"
#define WIFI_PASS "J4v3r1ana"

// --- Configuración MQTT ---
#define MQTT_BROKER "broker.hivemq.com"  
#define MQTT_PORT 1883
#define MQTT_CLIENT_ID "ESP32_CrisSantiPablo"
#define MQTT_TOPIC_MOVIMIENTO "esp32/movimiento"
#define MQTT_TOPIC_DISTANCIA "esp32/distancia"

#endif
```

Este archivo permite modificar fácilmente la configuración sin alterar la lógica del programa.

---

##  Conexión del Sensor HC-SR04

| HC-SR04 | ESP32 | Descripción |
|----------|--------|-------------|
| VCC | 5V | Alimentación |
| GND | GND | Tierra común |
| TRIG | GPIO 5 | Señal de disparo |
| ECHO | GPIO 18 | Señal de eco (⚠️ con divisor de voltaje) |

### Precaución con el Pin ECHO
El pin ECHO del sensor entrega una señal de **5V**, mientras que el ESP32 solo admite **3.3V**.  
Se debe usar un **divisor de voltaje** para proteger el microcontrolador.

**Divisor recomendado:**  
- R1 = 1 kΩ  
- R2 = 2 kΩ  

```
ECHO (HC-SR04)
  |
 [R1] (1k)
  |
  +-----> ECHO_PIN (GPIO 18 del ESP32)
  |
 [R2] (2k)
  |
 GND
```

---

##  Comunicación MQTT

El proyecto publica la distancia en el tema:
```
esp32/distancia
```
Y puede recibir comandos de movimiento (si se implementan motores) en:
```
esp32/movimiento
```

Broker utilizado: **test.mosquitto.org** (puedes reemplazarlo por otro broker local o en la nube).

---

##  Funcionamiento General

1. Conecta la ESP32 a la red WiFi especificada en `config.h`.
2. Establece conexión con el **broker MQTT**.
3. Ejecuta periódicamente la lectura del sensor.
4. Publica el valor de la distancia en el tema MQTT configurado.

<img width="757" height="561" alt="image" src="https://github.com/user-attachments/assets/4d9c7c69-4dc6-4f70-abda-ae5b471e069a" />

---

##  Próximos pasos sugeridos
- Implementar suscripción a `esp32/movimiento` para controlar los motores.  
- Añadir reconexión automática a WiFi y MQTT.  
- Crear un script en Python o Node.js para visualizar las lecturas en tiempo real.

---

##  Autores
**Pablo Boada Rozo, Santiago Prieto, Cristian Castañeda**  
Proyecto IoT - Universidad de La Sabana  
Fecha: Octubre 2025

