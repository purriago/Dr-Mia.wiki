# Diagrama(s) de flujo sobre las diferentes tareas que realiza el proyecto (A nivel de la solución)

# Código sobre las diferentes pruebas unitarias de sensores y actuadores
## Prueba Anillo Neopixel
``` 
import machine
import neopixel
import time

PIN_NEOPIXEL = 18  
NUM_LEDS = 16      

np = neopixel.NeoPixel(machine.Pin(PIN_NEOPIXEL), NUM_LEDS)

for i in range(NUM_LEDS):
    np[i] = (255, 0, 0)  # (R, G, B) - rojo
np.write()
```
## Prueba Leds UV / Transistor
```
from machine import Pin
import time

led_uv = Pin(19, Pin.OUT)

while True:
    led_uv.on()
    time.sleep(1)
    led_uv.off()
    time.sleep(1)
```
## Prueba Servidor Web para control de Leds
### HTML
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Control NeoPixel ESP32</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      padding: 20px;
      background-color: #111;
      color: white;
    }
    .slider {
      width: 80%;
    }
    label {
      display: block;
      margin-top: 20px;
    }
    input[type=range] {
      width: 100%;
    }
    #status {
      margin-top: 10px;
    }
    input, button {
      margin-top: 15px;
    }
  </style>
</head>
<body>
  <h1>Control NeoPixel ESP32</h1>

  <label for="ip">IP del ESP32:</label>
  <input type="text" id="ip" placeholder="Ej: 192.168.1.123" />

  <label>Rojo: <span id="rval">0</span></label>
  <input type="range" id="r" min="0" max="255" value="0" class="slider">

  <label>Verde: <span id="gval">0</span></label>
  <input type="range" id="g" min="0" max="255" value="0" class="slider">

  <label>Azul: <span id="bval">0</span></label>
  <input type="range" id="b" min="0" max="255" value="0" class="slider">

  <br><br>
  <button onclick="enviarColor()">Enviar Color</button>
  <button onclick="apagar()">Apagar</button>

  <div id="status"></div>

  <script>
    const r = document.getElementById('r');
    const g = document.getElementById('g');
    const b = document.getElementById('b');
    const rval = document.getElementById('rval');
    const gval = document.getElementById('gval');
    const bval = document.getElementById('bval');

    r.oninput = () => rval.textContent = r.value;
    g.oninput = () => gval.textContent = g.value;
    b.oninput = () => bval.textContent = b.value;

    function getIP() {
      const ip = document.getElementById("ip").value;
      if (!ip) {
        alert("192.168.0.17");
        return null;
      }
      return ip.startsWith("http") ? ip : `http://${ip}`;
    }

    function enviarColor() {
      const ip = getIP();
      if (!ip) return;

      const url = `${ip}/color?r=${r.value}&g=${g.value}&b=${b.value}`;
      fetch(url)
        .then(res => res.text())
        .then(data => {
          document.getElementById("status").textContent = "✅ " + data;
        })
        .catch(err => {
          document.getElementById("status").textContent = "❌ Error al enviar color";
        });
    }

    function apagar() {
      const ip = getIP();
      if (!ip) return;

      const url = `${ip}/off`;
      fetch(url)
        .then(res => res.text())
        .then(data => {
          document.getElementById("status").textContent = "✅ " + data;
        })
        .catch(err => {
          document.getElementById("status").textContent = "❌ Error al apagar LEDs";
        });
    }
  </script>
</body>
</html>
```
### Python
```
import network
import socket
import neopixel
import machine
import ure

# Configuración de red WiFi
SSID = '_____'
PASSWORD = '______'

# Pines
PIN_NEOPIXEL = 18  
NUM_LEDS = 16
PIN_UV = 19        

led_uv = machine.Pin(PIN_UV, machine.Pin.OUT)
led_uv.off()

np = neopixel.NeoPixel(machine.Pin(PIN_NEOPIXEL), NUM_LEDS)

wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(SSID, PASSWORD)

print("Conectando al WiFi...")
while not wlan.isconnected():
    pass

ip = wlan.ifconfig()[0]
print("Conectado. IP:", ip)

# Servidor HTTP
addr = socket.getaddrinfo('0.0.0.0', 80)[0][-1]
s = socket.socket()
s.bind(addr)
s.listen(5)
print("Servidor listo en http://%s" % ip)

def set_color(r, g, b):
    for i in range(NUM_LEDS):
        np[i] = (r, g, b)
    np.write()

while True:
    conn, addr = s.accept()
    print("Conexión desde", addr)
    request = conn.recv(1024).decode('utf-8')
    print("Petición:", request)

    match_color = ure.search(r'GET\s+/color\?r=(\d+)&g=(\d+)&b=(\d+)', request)
    match_uv_on = ure.search(r'GET\s+/uv\?state=on', request)
    match_uv_off = ure.search(r'GET\s+/uv\?state=off', request)

    if match_color:
        r = int(match_color.group(1))
        g = int(match_color.group(2))
        b = int(match_color.group(3))
        print("Color recibido:", r, g, b)
        set_color(r, g, b)
        response = "Color actualizado"

    elif match_uv_on:
        led_uv.on()
        print("LED UV encendido")
        response = "UV ON"

    elif match_uv_off:
        led_uv.off()
        print("LED UV apagado")
        response = "UV OFF"

    else:
        response = "Comando no reconocido"

    conn.send('HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\n\r\n')
    conn.send(response)
    conn.close()
```
# Diagramas o código explicado sobre el cómo interactúa con otras interfaces

# Otros códigos y plataformas usadas (NodeJS, Appinventor, etc).
**Tensorflow:** Biblioteca de código libre desarrollada por Google para satisfacer las necesidades de los usuarios a través de redes neuronales artificiales, facilita tanto la creación como la implementación de modelos de Aprendizaje Automático (AA). Librería con la que se desarrolla la IA.

**Visual Studio(Python):** Como editor principal de código

**Thonny:** Programación ESP32