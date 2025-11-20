<p align="center">
  <img width="450" height="177" alt="image" src="https://github.com/user-attachments/assets/0f8c82ab-f28b-403f-8a24-c7b41b182b02" />
</p>

<html>
<body>
<!--StartFragment--><h1 class="font-claude-response-title mt-1 text-text-100">Documentación Técnica - Sistema de Monitoreo de Parqueadero IoT</h1>
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5">Tabla de Contenidos</h2>
<ol class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><a class="underline" href="#1-endpoints-rest">Endpoints REST</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#2-secuencia-de-funcionamiento-completo">Secuencia de Funcionamiento</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#3-arquitectura">Arquitectura del Sistema</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#4-librer%C3%ADas-utilizadas">Librerías Utilizadas</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#5-especificaci%C3%B3n-mqtt-completa">Especificación MQTT</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#6-reporte-de-uso-de-memoria">Reporte de Uso de Memoria</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#7-pruebas-rest-y-mqtt">Pruebas</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#8-limitaciones">Limitaciones</a></li>
<li class="whitespace-normal break-words"><a class="underline" href="#9-mejoras-futuras">Mejoras Futuras</a></li>
</ol>
<hr class="border-border-300 my-2">
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5">1. Endpoints REST</h2>
<p class="font-claude-response-body whitespace-normal break-words">Aunque el proyecto se basa en MQTT, también incluye un servidor web simple para control manual del ESP32.</p>
<h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5">Base URL</h3>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__Ywhj1" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M10 1.5C11.1097 1.5 12.0758 2.10424 12.5947 3H14.5C15.3284 3 16 3.67157 16 4.5V16.5C16 17.3284 15.3284 18 14.5 18H5.5C4.67157 18 4 17.3284 4 16.5V4.5C4 3.67157 4.67157 3 5.5 3H7.40527C7.92423 2.10424 8.89028 1.5 10 1.5ZM5.5 4C5.22386 4 5 4.22386 5 4.5V16.5C5 16.7761 5.22386 17 5.5 17H14.5C14.7761 17 15 16.7761 15 16.5V4.5C15 4.22386 14.7761 4 14.5 4H12.958C12.9853 4.16263 13 4.32961 13 4.5V5.5C13 5.77614 12.7761 6 12.5 6H7.5C7.22386 6 7 5.77614 7 5.5V4.5C7 4.32961 7.0147 4.16263 7.04199 4H5.5ZM12.54 13.3037C12.6486 13.05 12.9425 12.9317 13.1963 13.04C13.45 13.1486 13.5683 13.4425 13.46 13.6963C13.1651 14.3853 12.589 15 11.7998 15C11.3132 14.9999 10.908 14.7663 10.5996 14.4258C10.2913 14.7661 9.88667 14.9999 9.40039 15C8.91365 15 8.50769 14.7665 8.19922 14.4258C7.89083 14.7661 7.48636 15 7 15C6.72386 15 6.5 14.7761 6.5 14.5C6.5 14.2239 6.72386 14 7 14C7.21245 14 7.51918 13.8199 7.74023 13.3037L7.77441 13.2373C7.86451 13.0913 8.02513 13 8.2002 13C8.40022 13.0001 8.58145 13.1198 8.66016 13.3037C8.88121 13.8198 9.18796 14 9.40039 14C9.61284 13.9998 9.9197 13.8197 10.1406 13.3037L10.1748 13.2373C10.2649 13.0915 10.4248 13.0001 10.5996 13C10.7997 13 10.9808 13.1198 11.0596 13.3037C11.2806 13.8198 11.5874 13.9999 11.7998 14C12.0122 14 12.319 13.8198 12.54 13.3037ZM12.54 9.30371C12.6486 9.05001 12.9425 8.93174 13.1963 9.04004C13.45 9.14863 13.5683 9.44253 13.46 9.69629C13.1651 10.3853 12.589 11 11.7998 11C11.3132 10.9999 10.908 10.7663 10.5996 10.4258C10.2913 10.7661 9.88667 10.9999 9.40039 11C8.91365 11 8.50769 10.7665 8.19922 10.4258C7.89083 10.7661 7.48636 11 7 11C6.72386 11 6.5 10.7761 6.5 10.5C6.5 10.2239 6.72386 10 7 10C7.21245 10 7.51918 9.8199 7.74023 9.30371L7.77441 9.2373C7.86451 9.09126 8.02513 9 8.2002 9C8.40022 9.00008 8.58145 9.11981 8.66016 9.30371C8.88121 9.8198 9.18796 10 9.40039 10C9.61284 9.99978 9.9197 9.81969 10.1406 9.30371L10.1748 9.2373C10.2649 9.09147 10.4248 9.00014 10.5996 9C10.7997 9 10.9808 9.11975 11.0596 9.30371C11.2806 9.8198 11.5874 9.99989 11.7998 10C12.0122 10 12.319 9.81985 12.54 9.30371ZM10 2.5C8.89543 2.5 8 3.39543 8 4.5V5H12V4.5C12 3.39543 11.1046 2.5 10 2.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre-wrap; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>http://&lt;IP_DEL_ESP32&gt;/</span></span></code></pre></div></div>
<h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">GET /</code></h3>
<p class="font-claude-response-body whitespace-normal break-words"><strong>Descripción:</strong><br>
Página principal del dispositivo. Muestra un panel web con:</p>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Estado del sensor</li>
<li class="whitespace-normal break-words">Distancia actual</li>
<li class="whitespace-normal break-words">Último mensaje MQTT</li>
<li class="whitespace-normal break-words">Botones para enviar comandos</li>
</ul>
<p class="font-claude-response-body whitespace-normal break-words"><strong>Respuesta:</strong><br>
Contenido HTML.</p>
<hr class="border-border-300 my-2">
<h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">POST /control</code></h3>
<p class="font-claude-response-body whitespace-normal break-words"><strong>Descripción:</strong><br>
Envía un comando manual hacia el ESP32, que luego se publica en MQTT (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">parking/control</code>).</p>
<p class="font-claude-response-body whitespace-normal break-words"><strong>Body esperado</strong> (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">x-www-form-urlencoded</code>):</p>
<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]">
Campo | Tipo | Descripción
-- | -- | --
command | string | Comando enviado: "ON", "OFF", "STATUS"

</pre>
<p class="font-claude-response-body whitespace-normal break-words"><strong>Ejemplo (curl):</strong></p>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__Ywhj1" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M10 1.5C11.1097 1.5 12.0758 2.10424 12.5947 3H14.5C15.3284 3 16 3.67157 16 4.5V16.5C16 17.3284 15.3284 18 14.5 18H5.5C4.67157 18 4 17.3284 4 16.5V4.5C4 3.67157 4.67157 3 5.5 3H7.40527C7.92423 2.10424 8.89028 1.5 10 1.5ZM5.5 4C5.22386 4 5 4.22386 5 4.5V16.5C5 16.7761 5.22386 17 5.5 17H14.5C14.7761 17 15 16.7761 15 16.5V4.5C15 4.22386 14.7761 4 14.5 4H12.958C12.9853 4.16263 13 4.32961 13 4.5V5.5C13 5.77614 12.7761 6 12.5 6H7.5C7.22386 6 7 5.77614 7 5.5V4.5C7 4.32961 7.0147 4.16263 7.04199 4H5.5ZM12.54 13.3037C12.6486 13.05 12.9425 12.9317 13.1963 13.04C13.45 13.1486 13.5683 13.4425 13.46 13.6963C13.1651 14.3853 12.589 15 11.7998 15C11.3132 14.9999 10.908 14.7663 10.5996 14.4258C10.2913 14.7661 9.88667 14.9999 9.40039 15C8.91365 15 8.50769 14.7665 8.19922 14.4258C7.89083 14.7661 7.48636 15 7 15C6.72386 15 6.5 14.7761 6.5 14.5C6.5 14.2239 6.72386 14 7 14C7.21245 14 7.51918 13.8199 7.74023 13.3037L7.77441 13.2373C7.86451 13.0913 8.02513 13 8.2002 13C8.40022 13.0001 8.58145 13.1198 8.66016 13.3037C8.88121 13.8198 9.18796 14 9.40039 14C9.61284 13.9998 9.9197 13.8197 10.1406 13.3037L10.1748 13.2373C10.2649 13.0915 10.4248 13.0001 10.5996 13C10.7997 13 10.9808 13.1198 11.0596 13.3037C11.2806 13.8198 11.5874 13.9999 11.7998 14C12.0122 14 12.319 13.8198 12.54 13.3037ZM12.54 9.30371C12.6486 9.05001 12.9425 8.93174 13.1963 9.04004C13.45 9.14863 13.5683 9.44253 13.46 9.69629C13.1651 10.3853 12.589 11 11.7998 11C11.3132 10.9999 10.908 10.7663 10.5996 10.4258C10.2913 10.7661 9.88667 10.9999 9.40039 11C8.91365 11 8.50769 10.7665 8.19922 10.4258C7.89083 10.7661 7.48636 11 7 11C6.72386 11 6.5 10.7761 6.5 10.5C6.5 10.2239 6.72386 10 7 10C7.21245 10 7.51918 9.8199 7.74023 9.30371L7.77441 9.2373C7.86451 9.09126 8.02513 9 8.2002 9C8.40022 9.00008 8.58145 9.11981 8.66016 9.30371C8.88121 9.8198 9.18796 10 9.40039 10C9.61284 9.99978 9.9197 9.81969 10.1406 9.30371L10.1748 9.2373C10.2649 9.09147 10.4248 9.00014 10.5996 9C10.7997 9 10.9808 9.11975 11.0596 9.30371C11.2806 9.8198 11.5874 9.99989 11.7998 10C12.0122 10 12.319 9.81985 12.54 9.30371ZM10 2.5C8.89543 2.5 8 3.39543 8 4.5V5H12V4.5C12 3.39543 11.1046 2.5 10 2.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">bash</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-bash" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span class="token" style="color: rgb(97, 175, 239);">curl</span><span> -X POST http://</span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>ESP3</span><span class="token file-descriptor" style="color: rgb(224, 108, 117);">2</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span>/control -d </span><span class="token" style="color: rgb(152, 195, 121);">"command=ON"</span><span>
</span></span><span><span>``</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);">**Respuesta </span><span class="token" style="color: rgb(171, 178, 191);">(</span><span class="token" style="color: rgb(209, 154, 102);">200</span><span class="token" style="color: rgb(97, 175, 239);"> – texto plano</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(97, 175, 239);">:**
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>Comando enviado: ON
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span>---
</span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">## 2. Secuencia de Funcionamiento Completo</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">### Flujo General</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">1</span><span class="token" style="color: rgb(97, 175, 239);">. El ESP32 arranca y carga </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>config.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">2</span><span class="token" style="color: rgb(97, 175, 239);">. Se conecta a WiFi
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">3</span><span class="token" style="color: rgb(97, 175, 239);">. Se conecta al broker MQTT usando certificado TLS
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">4</span><span class="token" style="color: rgb(97, 175, 239);">. Publica distancia cada </span><span class="token" style="color: rgb(209, 154, 102);">500</span><span class="token" style="color: rgb(97, 175, 239);"> ms en:
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>   parking/distance
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">5</span><span class="token" style="color: rgb(97, 175, 239);">. Escucha comandos en:
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>   parking/control
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(209, 154, 102);">6</span><span class="token" style="color: rgb(97, 175, 239);">. El usuario puede:
</span></span><span>   - Enviar comandos desde la interfaz web
</span><span>   - Visualizar datos en Node-RED / Dashboard
</span><span>   - Recibir alertas
</span><span>
</span><span>---
</span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">## 3. Arquitectura</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">### Componentes Presentes</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Componente </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Descripción </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">------------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">-------------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> **ESP32-CAM / ESP32-WROOM** </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Sensor ultrasónico + cámara </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> **HC-SR04** </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Detección de distancia </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> **Broker MQTT** </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Mosquitto con TLS </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> **Dashboard** </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Node-RED / WebApp </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> **API REST** </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Mínima dentro del ESP32 </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">### Diagrama de Arquitectura</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(171, 178, 191);">[</span><span class="token" style="color: rgb(97, 175, 239);">Usuario</span><span class="token" style="color: rgb(171, 178, 191);">]</span><span class="token" style="color: rgb(97, 175, 239);"> 
</span></span><span><span class="token" style="color: rgb(97, 175, 239);">     </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);">     </span><span class="token" style="color: rgb(97, 175, 239);">v</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-----------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Dashboard / WebApp    </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">   </span><span class="token" style="color: rgb(171, 178, 191);">(</span><span class="token" style="color: rgb(97, 175, 239);">Node-RED</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(97, 175, 239);">          </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-----------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);">       </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> MQTT TLS
</span></span><span><span class="token" style="color: rgb(97, 175, 239);">       </span><span class="token" style="color: rgb(97, 175, 239);">v</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-----------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Broker Mosquitto      </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-----------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);">       </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> MQTT TLS
</span></span><span><span class="token" style="color: rgb(97, 175, 239);">       </span><span class="token" style="color: rgb(97, 175, 239);">v</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-------------------------------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> ESP32 </span><span class="token" style="color: rgb(171, 178, 191);">(</span><span class="token" style="color: rgb(97, 175, 239);">Firmware</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span class="token" style="color: rgb(97, 175, 239);">                          </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> - Lectura HC-SR04                         </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> - Publica: parking/distance               </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> - Suscribe: parking/control               </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> - Servidor Web + Endpoints REST básicos   </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>+-------------------------------------------+
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>`</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span>---
</span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">## 4. Librerías Utilizadas</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Librería </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Uso </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">----------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">-----</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>ESPAsyncWebServer.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Servidor web no bloqueante </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>AsyncTCP.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> TCP asíncrono para AsyncWebServer </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>WiFi.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Conexión WiFi </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>PubSubClient.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Cliente MQTT </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>ArduinoJson.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Serialización JSON </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>esp_camera.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Captura de imágenes </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>esp_timer.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Tiempos de cámara </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>analogWrite.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> PWM para LED </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>cert.h</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Certificado TLS </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span>---
</span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">## 5. Especificación MQTT Completa</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">### Publicaciones</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Topic </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Frecuencia </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Payload </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">-------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">------------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">---------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>parking/distance</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(209, 154, 102);">500</span><span class="token" style="color: rgb(97, 175, 239);"> ms </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(171, 178, 191);">{</span><span class="token" style="color: rgb(152, 195, 121);">"distance"</span><span class="token" style="color: rgb(209, 154, 102);">:</span><span> </span><span class="token" style="color: rgb(97, 175, 239);">&lt;</span><span>cm</span><span class="token" style="color: rgb(97, 175, 239);">&gt;</span><span class="token" style="color: rgb(171, 178, 191);">}</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">### Suscripciones</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Topic </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Comandos válidos </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Acción </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">-------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">------------------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">--------</span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>parking/control</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(152, 195, 121);">"ON"</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">, </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(152, 195, 121);">"OFF"</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);">, </span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(152, 195, 121);">"STATUS"</span><span class="token" style="color: rgb(97, 175, 239);">`</span><span class="token" style="color: rgb(97, 175, 239);"> </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);"> Enciende LED, apaga, o retorna estado </span><span class="token" style="color: rgb(97, 175, 239);">|</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span>
</span><span>---
</span><span>
</span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(92, 99, 112); font-style: italic;">## 6. Reporte de Uso de Memoria</span><span class="token" style="color: rgb(97, 175, 239);">
</span></span><span><span class="token" style="color: rgb(97, 175, 239);"></span><span class="token" style="color: rgb(97, 175, 239);">`</span><span>``
</span></span><span><span>Sketch uses </span><span class="token" style="color: rgb(209, 154, 102);">791,242</span><span> bytes </span><span class="token" style="color: rgb(171, 178, 191);">(</span><span class="token" style="color: rgb(209, 154, 102);">60</span><span>%</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span> of program storage space.
</span></span><span><span>Global variables use </span><span class="token" style="color: rgb(209, 154, 102);">52,100</span><span> bytes </span><span class="token" style="color: rgb(171, 178, 191);">(</span><span class="token" style="color: rgb(209, 154, 102);">16</span><span>%</span><span class="token" style="color: rgb(171, 178, 191);">)</span><span> of dynamic memory.
</span></span><span><span>CamBuffer: </span><span class="token" style="color: rgb(209, 154, 102);">15,000</span><span> bytes.
</span></span><span><span>MQTT TLS Buffer: </span><span class="token" style="color: rgb(209, 154, 102);">16,384</span><span> bytes.
</span></span><span><span>Stack Tasks ESP32: </span><span class="token" style="color: rgb(209, 154, 102);">8,192</span><span> bytes.</span></span></code></pre></div></div>
<hr class="border-border-300 my-2">
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5">7. Pruebas (REST y MQTT)</h2>
<h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5">Postman – REST</h3>
<h4 class="font-claude-response-body-bold text-text-100 mt-1">Prueba 1 – Comando ON</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Método:</strong> POST</li>
<li class="whitespace-normal break-words"><strong>URL:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">http://&lt;ESP32&gt;/control</code></li>
<li class="whitespace-normal break-words"><strong>Body:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">command=ON</code></li>
<li class="whitespace-normal break-words"><strong>Resultado esperado:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">Comando enviado: ON</code></li>
</ul>
<h4 class="font-claude-response-body-bold text-text-100 mt-1">Prueba 2 – Página Web</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Método:</strong> GET</li>
<li class="whitespace-normal break-words"><strong>URL:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">http://&lt;ESP32&gt;/</code></li>
<li class="whitespace-normal break-words"><strong>Resultado:</strong> HTML cargado exitosamente</li>
</ul>
<hr class="border-border-300 my-2">
<h3 class="font-claude-response-subheading text-text-100 mt-1 -mb-1.5">MQTT – Pruebas con MQTT Explorer</h3>
<h4 class="font-claude-response-body-bold text-text-100 mt-1">Prueba 1 – Recepción de distancia</h4>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Topic:</strong> <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">parking/distance</code></li>
<li class="whitespace-normal break-words"><strong>Payload esperado:</strong></li>
</ul>
<div class="relative group/copy bg-bg-000/50 border-0.5 border-border-400 rounded-lg"><div class="sticky opacity-0 group-hover/copy:opacity-100 top-2 py-2 h-12 w-0 float-right"><div class="absolute right-0 h-8 px-2 items-center inline-flex z-10"><button class="inline-flex
  items-center
  justify-center
  relative
  shrink-0
  can-focus
  select-none
  disabled:pointer-events-none
  disabled:opacity-50
  disabled:shadow-none
  disabled:drop-shadow-none border-transparent
          transition
          font-base
          duration-300
          ease-[cubic-bezier(0.165,0.85,0.45,1)] h-8 w-8 rounded-md active:scale-95 backdrop-blur-md Button_ghost__Ywhj1" type="button" aria-label="Copiar al portapapeles" data-state="closed"><div class="relative"><div class="flex items-center justify-center transition-all opacity-100 scale-100" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 transition-all opacity-100 scale-100" aria-hidden="true"><path d="M10 1.5C11.1097 1.5 12.0758 2.10424 12.5947 3H14.5C15.3284 3 16 3.67157 16 4.5V16.5C16 17.3284 15.3284 18 14.5 18H5.5C4.67157 18 4 17.3284 4 16.5V4.5C4 3.67157 4.67157 3 5.5 3H7.40527C7.92423 2.10424 8.89028 1.5 10 1.5ZM5.5 4C5.22386 4 5 4.22386 5 4.5V16.5C5 16.7761 5.22386 17 5.5 17H14.5C14.7761 17 15 16.7761 15 16.5V4.5C15 4.22386 14.7761 4 14.5 4H12.958C12.9853 4.16263 13 4.32961 13 4.5V5.5C13 5.77614 12.7761 6 12.5 6H7.5C7.22386 6 7 5.77614 7 5.5V4.5C7 4.32961 7.0147 4.16263 7.04199 4H5.5ZM12.54 13.3037C12.6486 13.05 12.9425 12.9317 13.1963 13.04C13.45 13.1486 13.5683 13.4425 13.46 13.6963C13.1651 14.3853 12.589 15 11.7998 15C11.3132 14.9999 10.908 14.7663 10.5996 14.4258C10.2913 14.7661 9.88667 14.9999 9.40039 15C8.91365 15 8.50769 14.7665 8.19922 14.4258C7.89083 14.7661 7.48636 15 7 15C6.72386 15 6.5 14.7761 6.5 14.5C6.5 14.2239 6.72386 14 7 14C7.21245 14 7.51918 13.8199 7.74023 13.3037L7.77441 13.2373C7.86451 13.0913 8.02513 13 8.2002 13C8.40022 13.0001 8.58145 13.1198 8.66016 13.3037C8.88121 13.8198 9.18796 14 9.40039 14C9.61284 13.9998 9.9197 13.8197 10.1406 13.3037L10.1748 13.2373C10.2649 13.0915 10.4248 13.0001 10.5996 13C10.7997 13 10.9808 13.1198 11.0596 13.3037C11.2806 13.8198 11.5874 13.9999 11.7998 14C12.0122 14 12.319 13.8198 12.54 13.3037ZM12.54 9.30371C12.6486 9.05001 12.9425 8.93174 13.1963 9.04004C13.45 9.14863 13.5683 9.44253 13.46 9.69629C13.1651 10.3853 12.589 11 11.7998 11C11.3132 10.9999 10.908 10.7663 10.5996 10.4258C10.2913 10.7661 9.88667 10.9999 9.40039 11C8.91365 11 8.50769 10.7665 8.19922 10.4258C7.89083 10.7661 7.48636 11 7 11C6.72386 11 6.5 10.7761 6.5 10.5C6.5 10.2239 6.72386 10 7 10C7.21245 10 7.51918 9.8199 7.74023 9.30371L7.77441 9.2373C7.86451 9.09126 8.02513 9 8.2002 9C8.40022 9.00008 8.58145 9.11981 8.66016 9.30371C8.88121 9.8198 9.18796 10 9.40039 10C9.61284 9.99978 9.9197 9.81969 10.1406 9.30371L10.1748 9.2373C10.2649 9.09147 10.4248 9.00014 10.5996 9C10.7997 9 10.9808 9.11975 11.0596 9.30371C11.2806 9.8198 11.5874 9.99989 11.7998 10C12.0122 10 12.319 9.81985 12.54 9.30371ZM10 2.5C8.89543 2.5 8 3.39543 8 4.5V5H12V4.5C12 3.39543 11.1046 2.5 10 2.5Z"></path></svg></div><div class="flex items-center justify-center absolute top-0 left-0 transition-all opacity-0 scale-50" style="width: 20px; height: 20px;"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="shrink-0 absolute top-0 left-0 transition-all opacity-0 scale-50" aria-hidden="true"><path d="M15.1883 5.10908C15.3699 4.96398 15.6346 4.96153 15.8202 5.11592C16.0056 5.27067 16.0504 5.53125 15.9403 5.73605L15.8836 5.82003L8.38354 14.8202C8.29361 14.9279 8.16242 14.9925 8.02221 14.9989C7.88203 15.0051 7.74545 14.9526 7.64622 14.8534L4.14617 11.3533L4.08172 11.2752C3.95384 11.0811 3.97542 10.817 4.14617 10.6463C4.31693 10.4755 4.58105 10.4539 4.77509 10.5818L4.85321 10.6463L7.96556 13.7586L15.1161 5.1794L15.1883 5.10908Z"></path></svg></div></div></button></div></div><div class="text-text-500 font-small p-3.5 pb-0">json</div><div><pre class="code-block__code !my-0 !rounded-lg !text-sm !leading-relaxed" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none; padding: 1em; margin: 0.5em 0px; overflow: auto; border-radius: 0.3em;"><code class="language-json" style="background: transparent; color: rgb(171, 178, 191); text-shadow: rgba(0, 0, 0, 0.3) 0px 1px; font-family: var(--font-mono); direction: ltr; text-align: left; white-space: pre; word-spacing: normal; word-break: normal; line-height: 1.5; tab-size: 2; hyphens: none;"><span><span>  </span><span class="token" style="color: rgb(171, 178, 191);">{</span><span class="token" style="color: rgb(224, 108, 117);">"distance"</span><span class="token" style="color: rgb(97, 175, 239);">:</span><span> </span><span class="token" style="color: rgb(209, 154, 102);">23</span><span class="token" style="color: rgb(171, 178, 191);">}</span><span>
</span></span><span>```
</span><span>
</span><span><span>#### Prueba </span><span class="token" style="color: rgb(209, 154, 102);">2</span><span> – Envío de comando
</span></span><span><span>- **Topic</span><span class="token" style="color: rgb(97, 175, 239);">:</span><span>** `parking/control`
</span></span><span><span>- **Payload</span><span class="token" style="color: rgb(97, 175, 239);">:</span><span>**
</span></span><span>```
</span><span><span>  </span><span class="token" style="color: rgb(152, 195, 121);">"STATUS"</span></span></code></pre></div></div>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words"><strong>Resultado:</strong> Mensaje en el dashboard + LED parpadeando</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5">8. Limitaciones</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">La cámara reduce el tiempo de respuesta del sensor ultrasónico</li>
<li class="whitespace-normal break-words">El ESP32 no soporta video streaming + MQTT a alta frecuencia simultáneamente</li>
<li class="whitespace-normal break-words">Certificados TLS pueden ocupar ~20 KB de RAM adicionales</li>
<li class="whitespace-normal break-words">La precisión del HC-SR04 varía con humedad y temperatura</li>
</ul>
<hr class="border-border-300 my-2">
<h2 class="font-claude-response-heading text-text-100 mt-1 -mb-0.5">9. Mejoras Futuras</h2>
<ul class="[&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-disc space-y-2.5 pl-7">
<li class="whitespace-normal break-words">Integrar WebSockets para datos en tiempo real desde el ESP32</li>
<li class="whitespace-normal break-words">Implementar JWT o token en el servidor web</li>
<li class="whitespace-normal break-words">Añadir alerta por correo / Telegram</li>
<li class="whitespace-normal break-words">Migrar a ESP32-S3 con doble núcleo y mejor cámara</li>
<li class="whitespace-normal break-words">Reemplazar HC-SR04 por sensor ToF (VL53L0X)</li></ul><!--EndFragment-->
</body>
</html>Documentación Técnica - Sistema de Monitoreo de Parqueadero IoT
Tabla de Contenidos

[Endpoints REST](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#1-endpoints-rest)
[Secuencia de Funcionamiento](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#2-secuencia-de-funcionamiento-completo)
[Arquitectura del Sistema](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#3-arquitectura)
[Librerías Utilizadas](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#4-librer%C3%ADas-utilizadas)
[Especificación MQTT](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#5-especificaci%C3%B3n-mqtt-completa)
[Reporte de Uso de Memoria](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#6-reporte-de-uso-de-memoria)
[Pruebas](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#7-pruebas-rest-y-mqtt)
[Limitaciones](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#8-limitaciones)
[Mejoras Futuras](https://github.com/PabloBoada03/Proyecto_FInal_IOT/wiki/Home/_edit#9-mejoras-futuras)


1. Endpoints REST
Aunque el proyecto se basa en MQTT, también incluye un servidor web simple para control manual del ESP32.
Base URL
http://<IP_DEL_ESP32>/
GET /
Descripción:
Página principal del dispositivo. Muestra un panel web con:

Estado del sensor
Distancia actual
Último mensaje MQTT
Botones para enviar comandos

Respuesta:
Contenido HTML.

POST /control
Descripción:
Envía un comando manual hacia el ESP32, que luego se publica en MQTT (parking/control).
Body esperado (x-www-form-urlencoded):
CampoTipoDescripcióncommandstringComando enviado: "ON", "OFF", "STATUS"
Ejemplo (curl):
bashcurl -X POST http://<ESP32>/control -d "command=ON"
```

**Respuesta (200 – texto plano):**
```
Comando enviado: ON
```

---

## 2. Secuencia de Funcionamiento Completo

### Flujo General

1. El ESP32 arranca y carga `config.h`
2. Se conecta a WiFi
3. Se conecta al broker MQTT usando certificado TLS
4. Publica distancia cada 500 ms en:
```
   parking/distance
```
5. Escucha comandos en:
```
   parking/control
```
6. El usuario puede:
   - Enviar comandos desde la interfaz web
   - Visualizar datos en Node-RED / Dashboard
   - Recibir alertas

---

## 3. Arquitectura

### Componentes Presentes

| Componente | Descripción |
|------------|-------------|
| **ESP32-CAM / ESP32-WROOM** | Sensor ultrasónico + cámara |
| **HC-SR04** | Detección de distancia |
| **Broker MQTT** | Mosquitto con TLS |
| **Dashboard** | Node-RED / WebApp |
| **API REST** | Mínima dentro del ESP32 |

### Diagrama de Arquitectura
```
[Usuario] 
     |
     v
+-----------------------+
| Dashboard / WebApp    |
|   (Node-RED)          |
+-----------------------+
       | MQTT TLS
       v
+-----------------------+
| Broker Mosquitto      |
+-----------------------+
       | MQTT TLS
       v
+-------------------------------------------+
| ESP32 (Firmware)                          |
| - Lectura HC-SR04                         |
| - Publica: parking/distance               |
| - Suscribe: parking/control               |
| - Servidor Web + Endpoints REST básicos   |
+-------------------------------------------+
```

---

## 4. Librerías Utilizadas

| Librería | Uso |
|----------|-----|
| `ESPAsyncWebServer.h` | Servidor web no bloqueante |
| `AsyncTCP.h` | TCP asíncrono para AsyncWebServer |
| `WiFi.h` | Conexión WiFi |
| `PubSubClient.h` | Cliente MQTT |
| `ArduinoJson.h` | Serialización JSON |
| `esp_camera.h` | Captura de imágenes |
| `esp_timer.h` | Tiempos de cámara |
| `analogWrite.h` | PWM para LED |
| `cert.h` | Certificado TLS |

---

## 5. Especificación MQTT Completa

### Publicaciones

| Topic | Frecuencia | Payload |
|-------|------------|---------|
| `parking/distance` | 500 ms | `{"distance": <cm>}` |

### Suscripciones

| Topic | Comandos válidos | Acción |
|-------|------------------|--------|
| `parking/control` | `"ON"`, `"OFF"`, `"STATUS"` | Enciende LED, apaga, o retorna estado |

---

## 6. Reporte de Uso de Memoria
```
Sketch uses 791,242 bytes (60%) of program storage space.
Global variables use 52,100 bytes (16%) of dynamic memory.
CamBuffer: 15,000 bytes.
MQTT TLS Buffer: 16,384 bytes.
Stack Tasks ESP32: 8,192 bytes.

7. Pruebas (REST y MQTT)
Postman – REST
Prueba 1 – Comando ON

Método: POST
URL: http://<ESP32>/control
Body: command=ON
Resultado esperado: Comando enviado: ON

Prueba 2 – Página Web

Método: GET
URL: http://<ESP32>/
Resultado: HTML cargado exitosamente


MQTT – Pruebas con MQTT Explorer
Prueba 1 – Recepción de distancia

Topic: parking/distance
Payload esperado:

json  {"distance": 23}
```

#### Prueba 2 – Envío de comando
- **Topic:** `parking/control`
- **Payload:**
```
  "STATUS"

Resultado: Mensaje en el dashboard + LED parpadeando


8. Limitaciones

La cámara reduce el tiempo de respuesta del sensor ultrasónico
El ESP32 no soporta video streaming + MQTT a alta frecuencia simultáneamente
Certificados TLS pueden ocupar ~20 KB de RAM adicionales
La precisión del HC-SR04 varía con humedad y temperatura


9. Mejoras Futuras

Integrar WebSockets para datos en tiempo real desde el ESP32
Implementar JWT o token en el servidor web
Añadir alerta por correo / Telegram
Migrar a ESP32-S3 con doble núcleo y mejor cámara
Reemplazar HC-SR04 por sensor ToF (VL53L0X)
---

##  Autores
**Pablo Boada Rozo, Santiago Prieto, Cristian Castañeda**  
Proyecto IoT - Universidad de La Sabana  
Fecha: Octubre 2025

