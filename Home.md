<p align="center">
  <img width="450" height="177" alt="image" src="https://github.com/user-attachments/assets/0f8c82ab-f28b-403f-8a24-c7b41b182b02" />
</p>


<html>
<body>
<!--StartFragment--><h1 data-start="320" data-end="368"><strong data-start="322" data-end="368">1. Endpoints REST – Documentación Completa</strong></h1>
<p data-start="370" data-end="520">Aunque el proyecto se basa en MQTT, también incluye un servidor web simple para control manual del ESP32. A continuación está la documentación formal.</p>
<h3 data-start="522" data-end="538"><strong data-start="526" data-end="538">Base URL</strong></h3>
<pre class="overflow-visible!" data-start="539" data-end="569"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>http:</span><span><span class="hljs-comment">//&lt;IP_DEL_ESP32&gt;/</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="571" data-end="574">
<h2 data-start="576" data-end="590"><strong data-start="579" data-end="588">GET /</strong></h2>
<h3 data-start="591" data-end="613"><strong data-start="595" data-end="611">Descripción:</strong></h3>
<p data-start="614" data-end="673">Página principal del dispositivo. Muestra un panel web con:</p>
<ul data-start="675" data-end="772">
<li data-start="675" data-end="696">
<p data-start="677" data-end="696">Estado del sensor</p>
</li>
<li data-start="697" data-end="717">
<p data-start="699" data-end="717">Distancia actual</p>
</li>
<li data-start="718" data-end="741">
<p data-start="720" data-end="741">Último mensaje MQTT</p>
</li>
<li data-start="742" data-end="772">
<p data-start="744" data-end="772">Botones para enviar comandos</p>
</li>
</ul>
<h3 data-start="774" data-end="794"><strong data-start="778" data-end="792">Respuesta:</strong></h3>
<p data-start="795" data-end="810">Contenido HTML.</p>
<hr data-start="812" data-end="815">
<h2 data-start="817" data-end="839"><strong data-start="820" data-end="837">POST /control</strong></h2>
<h3 data-start="840" data-end="862"><strong data-start="844" data-end="860">Descripción:</strong></h3>
<p data-start="863" data-end="952">Envía un comando manual hacia el ESP32, que luego se publica en MQTT (<code data-start="933" data-end="950">parking/control</code>).</p>
<h3 data-start="954" data-end="1000"><strong data-start="958" data-end="1000">Body esperado (x-www-form-urlencoded):</strong></h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Campo | Tipo | Descripción
-- | -- | --
command | string | Comando enviado: "ON", "OFF", "STATUS"

</div></div>
<hr data-start="3524" data-end="3527">
<h1 data-start="3529" data-end="3563"><strong data-start="3531" data-end="3563">6. Reporte de Uso de Memoria</strong></h1>
<p data-start="3565" data-end="3650"><em data-start="3565" data-end="3650">(Puedes obtenerlo desde Arduino IDE → Compilar → Detalles. Aquí te dejo un modelo.)</em></p>
<pre class="overflow-visible!" data-start="3652" data-end="3864"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Sketch uses </span><span><span class="hljs-number">791</span></span><span>,</span><span><span class="hljs-number">242</span></span><span> </span><span><span class="hljs-built_in">bytes</span></span><span> (</span><span><span class="hljs-number">60</span></span><span>%) of program storage space.
Global variables use </span><span><span class="hljs-number">52</span></span><span>,</span><span><span class="hljs-number">100</span></span><span> </span><span><span class="hljs-built_in">bytes</span></span><span> (</span><span><span class="hljs-number">16</span></span><span>%) of dynamic memory.
CamBuffer: </span><span><span class="hljs-number">15</span></span><span>,</span><span><span class="hljs-number">000</span></span><span> </span><span><span class="hljs-built_in">bytes</span></span><span>.
MQTT TLS Buffer: </span><span><span class="hljs-number">16</span></span><span>,</span><span><span class="hljs-number">384</span></span><span> </span><span><span class="hljs-built_in">bytes</span></span><span>.
Stack Tasks ESP32: </span><span><span class="hljs-number">8</span></span><span>,</span><span><span class="hljs-number">192</span></span><span> </span><span><span class="hljs-built_in">bytes</span></span><span>.
</span></span></code></div></div></pre>
<hr data-start="3866" data-end="3869">
<h1 data-start="3871" data-end="3901"><strong data-start="3873" data-end="3901">7. Pruebas (REST y MQTT)</strong></h1>
<h2 data-start="3903" data-end="3924"><strong data-start="3906" data-end="3924">Postman – REST</strong></h2>
<h3 data-start="3925" data-end="3954"><strong data-start="3929" data-end="3954">Prueba 1 – Comando ON</strong></h3>
<ul data-start="3955" data-end="4090">
<li data-start="3955" data-end="3975">
<p data-start="3957" data-end="3975"><strong data-start="3957" data-end="3968">Método:</strong> POST</p>
</li>
<li data-start="3976" data-end="4013">
<p data-start="3978" data-end="4013"><strong data-start="3978" data-end="3986">URL:</strong> <code data-start="3987" data-end="4011">http://&lt;ESP32&gt;/control</code></p>
</li>
<li data-start="4014" data-end="4040">
<p data-start="4016" data-end="4040"><strong data-start="4016" data-end="4025">Body:</strong> <code data-start="4026" data-end="4038">command=ON</code></p>
</li>
<li data-start="4041" data-end="4090">
<p data-start="4043" data-end="4090"><strong data-start="4043" data-end="4066">Resultado esperado:</strong><br data-start="4066" data-end="4069">
<code data-start="4069" data-end="4090">Comando enviado: ON</code></p>
</li>
</ul>
<h3 data-start="4092" data-end="4121"><strong data-start="4096" data-end="4121">Prueba 2 – Página Web</strong></h3>
<ul data-start="4122" data-end="4216">
<li data-start="4122" data-end="4141">
<p data-start="4124" data-end="4141"><strong data-start="4124" data-end="4135">Método:</strong> GET</p>
</li>
<li data-start="4142" data-end="4172">
<p data-start="4144" data-end="4172"><strong data-start="4144" data-end="4152">URL:</strong> <code data-start="4153" data-end="4170">http://&lt;ESP32&gt;/</code></p>
</li>
<li data-start="4173" data-end="4216">
<p data-start="4175" data-end="4216"><strong data-start="4175" data-end="4189">Resultado:</strong> HTML cargado exitosamente.</p>
</li>
</ul>
<hr data-start="4218" data-end="4221">
<h2 data-start="4223" data-end="4262"><strong data-start="4226" data-end="4262">MQTT – Pruebas con MQTT Explorer</strong></h2>
<h3 data-start="4264" data-end="4305"><strong data-start="4268" data-end="4305">Prueba 1 – Recepción de distancia</strong></h3>
<ul data-start="4306" data-end="4355">
<li data-start="4306" data-end="4335">
<p data-start="4308" data-end="4335">Topic: <code data-start="4315" data-end="4333">parking/distance</code></p>
</li>
<li data-start="4336" data-end="4355">
<p data-start="4338" data-end="4355">Payload esperado:</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="4356" data-end="4380"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"distance"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-number">23</span></span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="4382" data-end="4417"><strong data-start="4386" data-end="4417">Prueba 2 – Envío de comando</strong></h3>
<ul data-start="4418" data-end="4457">
<li data-start="4418" data-end="4446">
<p data-start="4420" data-end="4446">Topic: <code data-start="4427" data-end="4444">parking/control</code></p>
</li>
<li data-start="4447" data-end="4457">
<p data-start="4449" data-end="4457">Payload:</p>
</li>
</ul>
<pre class="overflow-visible!" data-start="4458" data-end="4474"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-string">"STATUS"</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="4475" data-end="4531">
<li data-start="4475" data-end="4531">
<p data-start="4477" data-end="4531">Resultado → Mensaje en el dashboard + LED parpadeando.</p>
</li>
</ul>
<hr data-start="4533" data-end="4536">
<h1 data-start="4538" data-end="4559"><strong data-start="4540" data-end="4559">8. Limitaciones</strong></h1>
<ul data-start="4561" data-end="4834">
<li data-start="4561" data-end="4628">
<p data-start="4563" data-end="4628">La cámara reduce el tiempo de respuesta del sensor ultrasónico.</p>
</li>
<li data-start="4629" data-end="4710">
<p data-start="4631" data-end="4710">El ESP32 no soporta video streaming + MQTT a alta frecuencia simultáneamente.</p>
</li>
<li data-start="4711" data-end="4772">
<p data-start="4713" data-end="4772">Certificados TLS pueden ocupar ~20 KB de RAM adicionales.</p>
</li>
<li data-start="4773" data-end="4834">
<p data-start="4775" data-end="4834">La precisión del HC-SR04 varía con humedad y temperatura.</p>
</li>
</ul>
<hr data-start="4836" data-end="4839">
<h1 data-start="4841" data-end="4865"><strong data-start="4843" data-end="4865">9. Mejoras Futuras</strong></h1>
<ul data-start="4867" data-end="5125">
<li data-start="4867" data-end="4932">
<p data-start="4869" data-end="4932">Integrar WebSockets para datos en tiempo real desde el ESP32.</p>
</li>
<li data-start="4933" data-end="4980">
<p data-start="4935" data-end="4980">Implementar JWT o token en el servidor web.</p>
</li>
<li data-start="4981" data-end="5021">
<p data-start="4983" data-end="5021">Añadir alerta por correo / Telegram.</p>
</li>
<li data-start="5022" data-end="5076">
<p data-start="5024" data-end="5076">Migrar a ESP32-S3 con doble núcleo y mejor cámara.</p>
</li>
<li data-start="5077" data-end="5125">
<p data-start="5079" data-end="5125">Reemplazar HC-SR04 por sensor ToF (VL53L0X).</p></li></ul><!--EndFragment-->
</body>
</html>


## 10. Diagrama de Flujo del Sistema

A continuación se muestra el diagrama de flujo general del funcionamiento del firmware del ESP32, incluyendo:

- Inicialización del sistema (WiFi, MQTT, cámara, pines)
- Ciclo principal de lectura del sensor ultrasónico
- Publicación de datos en MQTT
- Recepción de comandos
- Manejo del servidor web
- Reconexión automática

### Diagrama

![Diagrama de flujo](https://github.com/PabloBoada03/Proyecto_FInal_IOT/blob/main/diagrama.png)


---
##  Autores
**Pablo Boada Rozo, Santiago Prieto, Cristian Castañeda**  
Proyecto IoT - Universidad de La Sabana  
Fecha: Octubre 2025

