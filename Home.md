<p align="center">
  <img width="450" height="177" alt="image" src="https://github.com/user-attachments/assets/0f8c82ab-f28b-403f-8a24-c7b41b182b02" />
</p>


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚗 Wiki - Sistema de Control ESP32 con MQTT</h1>
<h2>📋 Descripción General</h2>
<p>Sistema de control remoto para un carro robótico basado en <strong>ESP32</strong>, con comunicación <strong>MQTT segura (TLS)</strong>, servidor web integrado, sensor de distancia ultrasónico HC-SR04 y botón de emergencia.</p>
<hr>
<h2>🔧 Componentes Utilizados</h2>
<h3>Hardware</h3>
<ul>
<li><strong>ESP32</strong> (microcontrolador principal)</li>
<li><strong>Driver de motores L298N</strong> (controla 2 motores DC)</li>
<li><strong>Sensor ultrasónico HC-SR04</strong> (medición de distancia)</li>
<li><strong>2 motores DC</strong> con reductora</li>
<li><strong>Botón de emergencia</strong> (GPIO 4)</li>
<li><strong>Fuente de alimentación</strong> (baterías o adaptador)</li>
</ul>
<h3>Software</h3>
<ul>
<li><strong>Arduino IDE</strong> con soporte ESP32</li>
<li><strong>Broker MQTT</strong> (Mosquitto con TLS en puerto 8883)</li>
<li><strong>IP Webcam</strong> (Android) para streaming de video</li>
</ul>
<hr>
<h2>📡 Arquitectura del Sistema</h2>
<pre><code>[ESP32] &lt;──WiFi──&gt; [Broker MQTT TLS:8883]
   │                        │
   ├─&gt; Servidor Web (HTTP)  │
   ├─&gt; Sensor HC-SR04       │
   └─&gt; Control Motores      │
                            │
[Cliente Web/App] &lt;────────┘
</code></pre>
<hr>
<h2>🔌 Conexiones de Pines</h2>
<h3>Motores (L298N)</h3>

Pin ESP32 | Función
-- | --
GPIO 27 | ENA (PWM Motor A)
GPIO 26 | IN1 (Dirección A1)
GPIO 25 | IN2 (Dirección A2)
GPIO 32 | IN3 (Dirección B1)
GPIO 33 | IN4 (Dirección B2)
GPIO 14 | ENB (PWM Motor B)


<p><strong>Ejemplo de uso:</strong></p>
<pre><code>http://192.168.x.x/move?direction=forward&amp;speed=200&amp;duration=1500
</code></pre>
<hr>
<h2>🔐 Seguridad TLS/SSL</h2>
<h3>Certificado CA Incluido</h3>
<p>El sistema usa un certificado CA personalizado para conexión MQTT segura:</p>
<pre><code class="language-cpp">static const char root_ca[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
MIIFATCCAumgAwIBAgIUNz4NLCKoRpAZbUgqyB76mXJkjccwDQYJKoZIhvcNAQEL
...
-----END CERTIFICATE-----)EOF";
</code></pre>
<p><strong>Características:</strong></p>
<ul>
<li>Emisor: <code>IoTCA</code></li>
<li>Válido: 2025-2035 (10 años)</li>
<li>Tipo: Certificado raíz autofirmado</li>
<li>Algoritmo: RSA 4096 bits + SHA-256</li>
</ul>
<hr>
<h2>📏 Sensor de Distancia</h2>
<h3>Especificaciones HC-SR04</h3>
<ul>
<li><strong>Rango:</strong> 2-400 cm</li>
<li><strong>Frecuencia de muestreo:</strong> Cada 500 ms</li>
<li><strong>Precisión:</strong> ±3 mm</li>
<li><strong>Ángulo:</strong> 15°</li>
</ul>
<h3>Cálculo de Distancia</h3>
<pre><code class="language-cpp">float distancia = duracion * 0.034 / 2;
</code></pre>
<ul>
<li>Velocidad del sonido: 343 m/s (0.034 cm/μs)</li>
<li>División por 2: ida y vuelta del pulso</li>
</ul>
<hr>
<h2>🛑 Sistema de Emergencia</h2>
<h3>Interrupción por Hardware</h3>
<pre><code class="language-cpp">void IRAM_ATTR stopInterrupt() {
    stopFlag = true;
    // Detener todos los motores inmediatamente
}
</code></pre>
<p><strong>Funcionamiento:</strong></p>
<ul>
<li>Presionar el botón en GPIO 4</li>
<li>Interrupción <code>FALLING</code> (flanco descendente)</li>
<li>Detención inmediata de motores</li>
<li>No requiere procesamiento del loop principal</li>
</ul>
<hr>
<h2>📹 Integración con Cámara IP</h2>
<h3>Configuración de IP Webcam</h3>
<ol>
<li>Instalar <strong>IP Webcam</strong> en Android</li>
<li>Conectar a la misma red WiFi que el ESP32</li>
<li>Iniciar servidor (puerto 8080)</li>
<li>Ingresar URL en la interfaz web:
<pre><code>http://TU_IP_MOVIL:8080/video
</code></pre></li>
</ol>
<p><strong>Formatos alternativos:</strong></p>
<ul>
<li><code>/videofeed</code> - Stream MJPEG</li>
<li><code>/shot.jpg</code> - Imagen estática</li>
</ul>
<hr>
<h2>🚀 Proceso de Flasheo</h2>
<h3>Resultado de Compilación</h3>
<pre><code>Wrote 936384 bytes (598300 compressed) at 0x00010000 in 8.2 seconds
Effective rate: 910.3 kbit/s
Hash of data verified.
</code></pre>
<p><strong>Interpretación:</strong></p>
<ul>
<li><strong>936,384 bytes</strong> - Tamaño del firmware sin comprimir</li>
<li><strong>598,300 bytes</strong> - Tamaño comprimido (64% de compresión)</li>
<li><strong>8.2 segundos</strong> - Tiempo de escritura</li>
<li><strong>910.3 kbit/s</strong> - Velocidad efectiva de transferencia</li>
<li><strong>Hash verificado</strong> - Integridad confirmada</li>
</ul>
<h3>Comandos de Flasheo</h3>
<pre><code class="language-bash"># Compilar y flashear
arduino-cli compile --fqbn esp32:esp32:esp32 .
arduino-cli upload -p /dev/ttyUSB0 --fqbn esp32:esp32:esp32 .

# O usando platformio
pio run --target upload
</code></pre>
<hr>
<h2>📊 Monitoreo del Sistema</h2>
<h3>Mensajes de Debug</h3>
<p>El sistema imprime información en el puerto serial (115200 baud):</p>
<pre><code>🚗 === ESP32 - MQTT + WEB SERVER ===
🔌 Conectando a WiFi...
✅ WiFi conectado!
📡 IP local: 192.168.x.x
📶 RSSI: -45 dBm
🔗 Conectando a broker MQTT... ✅
📬 Suscrito: esp32/comando
🌐 Servidor HTTP iniciado
✅ Sistema listo
</code></pre>
<h3>Indicadores de Estado</h3>
<ul>
<li>🔌 WiFi: Conexión y RSSI</li>
<li>🔗 MQTT: Estado de conexión</li>
<li>📏 Sensor: Lecturas en tiempo real</li>
<li>🎮 Comandos: Origen (HTTP/MQTT)</li>
</ul>
<hr>
<h2>🔄 Reconexión Automática</h2>
<h3>Estrategia de Recuperación</h3>
<pre><code class="language-cpp">// WiFi: Reconectar cada 30 segundos
intervaloReconexion = 30000 ms

// MQTT: Reconectar cada 5 segundos
if (!client.connected() &amp;&amp; ahora - ultimaReconexion &gt;= 5000)
</code></pre>
<p><strong>Características:</strong></p>
<ul>
<li>Reconexión automática sin reinicio</li>
<li>Mantiene configuración de red</li>
<li>Restablece suscripciones MQTT</li>
<li>Heartbeat cada 10 segundos</li>
</ul>
<hr>
<h2>🎯 Casos de Uso</h2>
<h3>1. Control Remoto vía MQTT</h3>
<pre><code class="language-bash"># Publicar comando
mosquitto_pub -h 10.103.56.214 -p 8883 \
  --cafile ca.crt \
  -t esp32/comando \
  -m '{"dir":"forward","speed":255,"duration":2000}'
</code></pre>
<h3>2. Control vía Web</h3>
<p>Abrir en navegador:</p>
<pre><code>http://192.168.x.x/
</code></pre>
<p>Usar los botones de dirección o enviar comandos personalizados.</p>
<h3>3. Monitoreo de Distancia</h3>
<pre><code class="language-bash"># Suscribirse a sensor
mosquitto_sub -h 10.103.56.214 -p 8883 \
  --cafile ca.crt \
  -t esp32/distancia
</code></pre>
<hr>
<h2>⚠️ Limitaciones y Consideraciones</h2>
<h3>Rango de Operación</h3>
<ul>
<li><strong>WiFi:</strong> Depende del router (típicamente 10-50 metros)</li>
<li><strong>Sensor:</strong> 2-400 cm (ángulo de 15°)</li>
<li><strong>Batería:</strong> Autonomía depende de la capacidad y uso</li>
</ul>
<h3>Restricciones de Velocidad</h3>
<pre><code class="language-cpp">velocidad = constrain(speed, 0, 255);  // PWM
duration = constrain(duration, 100, 5000);  // ms
</code></pre>
<h3>Seguridad</h3>
<ul>
<li>TLS en MQTT (puerto 8883)</li>
<li>Sin autenticación de usuario (agregar si es necesario)</li>
<li>Certificado CA debe coincidir con el broker</li>
</ul>
<hr>
<h2>🐛 Solución de Problemas</h2>
<h3>WiFi no conecta</h3>
<ol>
<li>Verificar SSID y contraseña en <code>config.h</code></li>
<li>Comprobar que el ESP32 esté en rango</li>
<li>Revisar serial para mensajes de error</li>
</ol>
<h3>MQTT desconectado</h3>
<ol>
<li>Verificar IP del broker: <code>10.103.56.214</code></li>
<li>Confirmar que Mosquitto esté corriendo con TLS</li>
<li>Validar certificado CA</li>
<li>Verificar firewall/puertos</li>
</ol>
<h3>Motores no responden</h3>
<ol>
<li>Comprobar conexiones del L298N</li>
<li>Verificar alimentación de los motores</li>
<li>Revisar pines en <code>config.h</code></li>
<li>Probar con el endpoint <code>/move</code> directamente</li>
</ol>
<h3>Sensor sin lecturas</h3>
<ol>
<li>Verificar conexiones TRIG/ECHO</li>
<li>Comprobar rango (2-400 cm)</li>
<li>Evitar superficies que absorben sonido</li>
</ol>
<hr>
<h2>📚 Librerías Necesarias</h2>
<pre><code class="language-cpp">#include &lt;WiFi.h&gt;              // WiFi del ESP32
#include &lt;WiFiClientSecure.h&gt;  // TLS/SSL
#include &lt;PubSubClient.h&gt;       // Cliente MQTT
#include &lt;WebServer.h&gt;          // Servidor HTTP
#include &lt;ArduinoJson.h&gt;        // Parseo JSON
</code></pre>
<p><strong>Instalación:</strong></p>
<pre><code class="language-bash"># Via Arduino IDE Library Manager
PubSubClient by Nick O'Leary
ArduinoJson by Benoit Blanchon

# O via platformio
lib_deps = 
    knolleary/PubSubClient@^2.8
    bblanchon/ArduinoJson@^6.21.3
</code></pre>
<hr>
<h2>🎓 Créditos</h2>
<p><strong>Proyecto:</strong> Sistema de Control ESP32<br>
<strong>Autores:</strong> CrisSantiPablo<br>
<strong>Cliente MQTT:</strong> ESP32_CrisSantiPablo<br>
<strong>Red:</strong> Prieto Hotspot<br>
<strong>Broker:</strong> 10.103.56.214:8883</p>
<hr>
<h2>📄 Licencia</h2>
<p>Este proyecto es de código abierto y puede ser modificado y distribuido libremente para fines educativos y personales.</p>
<hr>
<h2>🔗 Referencias</h2>
<ul>
<li><a href="https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf">ESP32 Datasheet</a></li>
<li><a href="https://www.st.com/resource/en/datasheet/l298.pdf">L298N Motor Driver</a></li>
<li><a href="https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf">HC-SR04 Ultrasonic Sensor</a></li>
<li><a href="https://mqtt.org/">MQTT Protocol</a></li>
<li><a href="https://arduinojson.org/">ArduinoJson Documentation</a></li>
<li><a href="https://pubsubclient.knolleary.net/">PubSubClient Library</a></li>
</ul>
<hr>
<p><strong>Última actualización:</strong> Noviembre 2025<br>
<strong>Versión del firmware:</strong> 936,384 bytes (598,300 comprimido)</p></body></html><!--EndFragment-->
</body>
</html># 🚗 Wiki - Sistema de Control ESP32 con MQTT

## 📋 Descripción General

Sistema de control remoto para un carro robótico basado en **ESP32**, con comunicación **MQTT segura (TLS)**, servidor web integrado, sensor de distancia ultrasónico HC-SR04 y botón de emergencia.

---

## 🔧 Componentes Utilizados

### Hardware
- **ESP32** (microcontrolador principal)
- **Driver de motores L298N** (controla 2 motores DC)
- **Sensor ultrasónico HC-SR04** (medición de distancia)
- **2 motores DC** con reductora
- **Botón de emergencia** (GPIO 4)
- **Fuente de alimentación** (baterías o adaptador)

### Software
- **Arduino IDE** con soporte ESP32
- **Broker MQTT** (Mosquitto con TLS en puerto 8883)
- **IP Webcam** (Android) para streaming de video

---

## 📡 Arquitectura del Sistema

```
[ESP32] <──WiFi──> [Broker MQTT TLS:8883]
   │                        │
   ├─> Servidor Web (HTTP)  │
   ├─> Sensor HC-SR04       │
   └─> Control Motores      │
                            │
[Cliente Web/App] <────────┘
```

---

## 🔌 Conexiones de Pines

### Motores (L298N)
| Pin ESP32 | Función |
|-----------|---------|
| GPIO 27 | ENA (PWM Motor A) |
| GPIO 26 | IN1 (Dirección A1) |
| GPIO 25 | IN2 (Dirección A2) |
| GPIO 32 | IN3 (Dirección B1) |
| GPIO 33 | IN4 (Dirección B2) |
| GPIO 14 | ENB (PWM Motor B) |

### Sensor HC-SR04
| Pin ESP32 | Función |
|-----------|---------|
| GPIO 12 | TRIG (Trigger) |
| GPIO 13 | ECHO (Echo) |

### Botón de Emergencia
| Pin ESP32 | Función |
|-----------|---------|
| GPIO 4 | STOP (con pull-up interno) |

---

## 📶 Configuración WiFi y MQTT

### Configuración de Red
```cpp
#define WIFI_SSID "Prieto Hotspot"
#define WIFI_PASS "J4v3r1ana"
```

### Broker MQTT
```cpp
#define MQTT_BROKER "10.103.56.214"
#define MQTT_PORT 8883  // TLS seguro
#define MQTT_CLIENT_ID "ESP32_CrisSantiPablo"
```

### Tópicos MQTT
| Tópico | Tipo | Descripción |
|--------|------|-------------|
| `esp32/comando` | Sub | Recibe comandos de movimiento |
| `esp32/movimiento` | Pub | Publica estado de movimiento |
| `esp32/distancia` | Pub | Publica lecturas del sensor |
| `esp32/status` | Pub | Estado del sistema al conectar |
| `esp32/heartbeat` | Pub | Señal de vida cada 10s |

---

## 🎮 Comandos de Control

### Formato JSON para MQTT
```json
{
  "dir": "forward",
  "speed": 200,
  "duration": 1000
}
```

**Direcciones válidas:**
- `forward` - Adelante
- `backward` - Atrás
- `left` - Izquierda (giro)
- `right` - Derecha (giro)
- `stop` - Detener

**Parámetros:**
- `speed`: 0-255 (PWM)
- `duration`: 100-5000 ms

### Endpoints HTTP

| Endpoint | Método | Parámetros | Descripción |
|----------|--------|------------|-------------|
| `/` | GET | - | Interfaz web principal |
| `/move` | GET | `direction`, `speed`, `duration` | Ejecutar movimiento |
| `/mqtt` | GET | - | Estado de conexión MQTT |
| `/distance` | GET | - | Última lectura del sensor |
| `/status` | GET | - | Estado completo del sistema |

**Ejemplo de uso:**
```
http://192.168.x.x/move?direction=forward&speed=200&duration=1500
```

---

## 🔐 Seguridad TLS/SSL

### Certificado CA Incluido
El sistema usa un certificado CA personalizado para conexión MQTT segura:

```cpp
static const char root_ca[] PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
MIIFATCCAumgAwIBAgIUNz4NLCKoRpAZbUgqyB76mXJkjccwDQYJKoZIhvcNAQEL
...
-----END CERTIFICATE-----)EOF";
```

**Características:**
- Emisor: `IoTCA`
- Válido: 2025-2035 (10 años)
- Tipo: Certificado raíz autofirmado
- Algoritmo: RSA 4096 bits + SHA-256

---

## 📏 Sensor de Distancia

### Especificaciones HC-SR04
- **Rango:** 2-400 cm
- **Frecuencia de muestreo:** Cada 500 ms
- **Precisión:** ±3 mm
- **Ángulo:** 15°

### Cálculo de Distancia
```cpp
float distancia = duracion * 0.034 / 2;
```
- Velocidad del sonido: 343 m/s (0.034 cm/μs)
- División por 2: ida y vuelta del pulso

---

## 🛑 Sistema de Emergencia

### Interrupción por Hardware
```cpp
void IRAM_ATTR stopInterrupt() {
    stopFlag = true;
    // Detener todos los motores inmediatamente
}
```

**Funcionamiento:**
- Presionar el botón en GPIO 4
- Interrupción `FALLING` (flanco descendente)
- Detención inmediata de motores
- No requiere procesamiento del loop principal

---

## 📹 Integración con Cámara IP

### Configuración de IP Webcam
1. Instalar **IP Webcam** en Android
2. Conectar a la misma red WiFi que el ESP32
3. Iniciar servidor (puerto 8080)
4. Ingresar URL en la interfaz web:
   ```
   http://TU_IP_MOVIL:8080/video
   ```

**Formatos alternativos:**
- `/videofeed` - Stream MJPEG
- `/shot.jpg` - Imagen estática

---

## 🚀 Proceso de Flasheo

### Resultado de Compilación
```
Wrote 936384 bytes (598300 compressed) at 0x00010000 in 8.2 seconds
Effective rate: 910.3 kbit/s
Hash of data verified.
```

**Interpretación:**
- **936,384 bytes** - Tamaño del firmware sin comprimir
- **598,300 bytes** - Tamaño comprimido (64% de compresión)
- **8.2 segundos** - Tiempo de escritura
- **910.3 kbit/s** - Velocidad efectiva de transferencia
- **Hash verificado** - Integridad confirmada

### Comandos de Flasheo
```bash
# Compilar y flashear
arduino-cli compile --fqbn esp32:esp32:esp32 .
arduino-cli upload -p /dev/ttyUSB0 --fqbn esp32:esp32:esp32 .

# O usando platformio
pio run --target upload
```

---

## 📊 Monitoreo del Sistema

### Mensajes de Debug
El sistema imprime información en el puerto serial (115200 baud):

```
🚗 === ESP32 - MQTT + WEB SERVER ===
🔌 Conectando a WiFi...
✅ WiFi conectado!
📡 IP local: 192.168.x.x
📶 RSSI: -45 dBm
🔗 Conectando a broker MQTT... ✅
📬 Suscrito: esp32/comando
🌐 Servidor HTTP iniciado
✅ Sistema listo
```

### Indicadores de Estado
- 🔌 WiFi: Conexión y RSSI
- 🔗 MQTT: Estado de conexión
- 📏 Sensor: Lecturas en tiempo real
- 🎮 Comandos: Origen (HTTP/MQTT)

---

## 🔄 Reconexión Automática

### Estrategia de Recuperación
```cpp
// WiFi: Reconectar cada 30 segundos
intervaloReconexion = 30000 ms

// MQTT: Reconectar cada 5 segundos
if (!client.connected() && ahora - ultimaReconexion >= 5000)
```

**Características:**
- Reconexión automática sin reinicio
- Mantiene configuración de red
- Restablece suscripciones MQTT
- Heartbeat cada 10 segundos

---

## 🎯 Casos de Uso

### 1. Control Remoto vía MQTT
```bash
# Publicar comando
mosquitto_pub -h 10.103.56.214 -p 8883 \
  --cafile ca.crt \
  -t esp32/comando \
  -m '{"dir":"forward","speed":255,"duration":2000}'
```

### 2. Control vía Web
Abrir en navegador:
```
http://192.168.x.x/
```
Usar los botones de dirección o enviar comandos personalizados.

### 3. Monitoreo de Distancia
```bash
# Suscribirse a sensor
mosquitto_sub -h 10.103.56.214 -p 8883 \
  --cafile ca.crt \
  -t esp32/distancia
```

---

## ⚠️ Limitaciones y Consideraciones

### Rango de Operación
- **WiFi:** Depende del router (típicamente 10-50 metros)
- **Sensor:** 2-400 cm (ángulo de 15°)
- **Batería:** Autonomía depende de la capacidad y uso

### Restricciones de Velocidad
```cpp
velocidad = constrain(speed, 0, 255);  // PWM
duration = constrain(duration, 100, 5000);  // ms
```

### Seguridad
- TLS en MQTT (puerto 8883)
- Sin autenticación de usuario (agregar si es necesario)
- Certificado CA debe coincidir con el broker

---

## 🐛 Solución de Problemas

### WiFi no conecta
1. Verificar SSID y contraseña en `config.h`
2. Comprobar que el ESP32 esté en rango
3. Revisar serial para mensajes de error

### MQTT desconectado
1. Verificar IP del broker: `10.103.56.214`
2. Confirmar que Mosquitto esté corriendo con TLS
3. Validar certificado CA
4. Verificar firewall/puertos

### Motores no responden
1. Comprobar conexiones del L298N
2. Verificar alimentación de los motores
3. Revisar pines en `config.h`
4. Probar con el endpoint `/move` directamente

### Sensor sin lecturas
1. Verificar conexiones TRIG/ECHO
2. Comprobar rango (2-400 cm)
3. Evitar superficies que absorben sonido

---

## 📚 Librerías Necesarias

```cpp
#include <WiFi.h>              // WiFi del ESP32
#include <WiFiClientSecure.h>  // TLS/SSL
#include <PubSubClient.h>       // Cliente MQTT
#include <WebServer.h>          // Servidor HTTP
#include <ArduinoJson.h>        // Parseo JSON
```

**Instalación:**
```bash
# Via Arduino IDE Library Manager
PubSubClient by Nick O'Leary
ArduinoJson by Benoit Blanchon

# O via platformio
lib_deps = 
    knolleary/PubSubClient@^2.8
    bblanchon/ArduinoJson@^6.21.3
```

---

## 🎓 Créditos

**Proyecto:** Sistema de Control ESP32  
**Autores:** CrisSantiPablo  
**Cliente MQTT:** ESP32_CrisSantiPablo  
**Red:** Prieto Hotspot  
**Broker:** 10.103.56.214:8883

---

## 📄 Licencia

Este proyecto es de código abierto y puede ser modificado y distribuido libremente para fines educativos y personales.

---

## 🔗 Referencias

- [[ESP32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
- [[L298N Motor Driver](https://www.st.com/resource/en/datasheet/l298.pdf)](https://www.st.com/resource/en/datasheet/l298.pdf)
- [[HC-SR04 Ultrasonic Sensor](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)](https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf)
- [[MQTT Protocol](https://mqtt.org/)](https://mqtt.org/)
- [[ArduinoJson Documentation](https://arduinojson.org/)](https://arduinojson.org/)
- [[PubSubClient Library](https://pubsubclient.knolleary.net/)](https://pubsubclient.knolleary.net/)

---

**Última actualización:** Noviembre 2025  
**Versión del firmware:** 936,384 bytes (598,300 comprimido)

---
##  Autores
**Pablo Boada Rozo, Santiago Prieto, Cristian Castañeda**  
Proyecto IoT - Universidad de La Sabana  
Fecha: Octubre 2025

