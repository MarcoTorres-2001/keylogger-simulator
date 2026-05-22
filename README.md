# Simulación Académica de Keylogger en Python

> Proyecto desarrollado con fines educativos y de investigación para estudiar captura de eventos del teclado, monitoreo de ventanas activas y automatización de reportes mediante correo electrónico.

---

## ⚠️ Disclaimer / Aviso de uso

Este proyecto fue creado **exclusivamente con fines académicos, educativos y de investigación** para analizar conceptos relacionados con:

- Captura de eventos del teclado
- Programación orientada a eventos
- Monitoreo de contexto de ejecución
- Automatización mediante correo electrónico
- Seguridad informática y análisis de software

**No se promueve, respalda ni autoriza el uso de este código con fines maliciosos**, incluyendo espionaje, robo de información, acceso no autorizado o cualquier actividad que vulnere la privacidad de terceros o incumpla la legislación aplicable.

El autor no se hace responsable por el uso indebido del software.

---

## Descripción

Este proyecto implementa una **simulación académica de keylogger** desarrollada en Python.

La aplicación registra eventos del teclado y genera un archivo de salida que incluye información contextual adicional como la ventana activa, fecha y hora del evento. Después de cierto número de registros, el archivo puede enviarse automáticamente por correo electrónico usando SMTP sobre SSL.

### Funcionalidades implementadas

- Captura de pulsaciones mediante `pynput`
- Registro de texto en archivo local (`log.txt`)
- Obtención de ventana activa usando `win32gui`
- Registro de fecha y hora
- Manejo de teclas especiales:
  - `ENTER`
  - `BACKSPACE`
  - `SPACE`
  - `CAPS LOCK`
- Generación de reportes automáticos
- Envío por correo electrónico con archivos adjuntos
- Finalización de ejecución mediante tecla `ESC`

---

## Tecnologías utilizadas

- Python 3
- pynput
- pywin32
- smtplib
- ssl
- email.mime

---

## Dependencias

Instalar dependencias:

```bash
pip install pynput pywin32
```

---

## Estructura del proyecto

```text
.
├── keylogger.py
├── log.txt
└── README.md
```

### Archivos

| Archivo | Descripción |
|----------|------------|
| `keylogger.py` | Código principal |
| `log.txt` | Archivo de registro generado durante la ejecución |
| `README.md` | Documentación del proyecto |

---

## Funcionamiento general

El programa inicia un listener del teclado mediante:

```python
Listener(on_press=on_press, on_release=on_release)
```

Cada pulsación se almacena temporalmente hasta detectar:

```text
ENTER
```

Al presionar `ENTER`:

1. Se procesan las teclas capturadas
2. Se manejan caracteres especiales
3. Se obtiene la ventana activa
4. Se agrega fecha y hora
5. Se escribe el resultado en `log.txt`

Ejemplo de salida:

```text
Ventana: Bloc de notas   20/05/26   11:53:21   Hola mundo
```

---

## Registro de contexto

La función `write_file()` agrega información adicional:

```python
active_window = win32gui.GetWindowText(
    win32gui.GetForegroundWindow()
)
```

Cada entrada registra:

- Ventana activa
- Fecha
- Hora
- Texto capturado

Ejemplo:

```text
Ventana: Google Chrome   20/05/26   14:22:10   Ejemplo
```

---

## Envío automático de reportes

Después de cierto número de eventos (`ENTER`), el programa ejecuta:

```python
email()
```

Proceso:

1. Se abre `log.txt`
2. Se adjunta al mensaje
3. Se crea conexión SSL
4. Se autentica contra Gmail SMTP
5. Se envía el reporte
6. Se elimina el archivo local

Servidor utilizado:

```text
smtp.gmail.com:465
```

---

## Configuración

Modificar las credenciales dentro de:

```python
def email():
```

Actualizar:

```python
username = "correo@gmail.com"
password = "contraseña_aplicacion"

destinatario = "correo@gmail.com"
```

### Recomendación de seguridad

No almacenar credenciales directamente en el código.

Usar variables de entorno:

```python
import os

username = os.getenv("EMAIL_USER")
password = os.getenv("EMAIL_PASS")

destinatario = os.getenv("EMAIL_DEST")
```

Ejemplo:

### Linux

```bash
export EMAIL_USER="correo@gmail.com"
export EMAIL_PASS="clave"
```

### Windows

```cmd
set EMAIL_USER=correo@gmail.com
set EMAIL_PASS=clave
```

---

## Ejecución

Ejecutar:

```bash
python keylogger.py
```

Finalizar ejecución:

```text
ESC
```

---

## Flujo de ejecución

```text
Inicio
   |
   +--> Reinicia log.txt
   |
   +--> Inicia Listener
            |
            +--> Captura teclas
            |
            +--> ENTER detectado
                    |
                    +--> Procesa texto
                    |
                    +--> Guarda ventana / fecha / hora
                    |
                    +--> Escribe log
                    |
                    +--> ¿Cantidad límite?
                               |
                               +--> Sí -> Envía correo
                               |
                               +--> No -> Continuar
```

---

## Consideraciones académicas

Este proyecto puede utilizarse para estudiar:

- Seguridad informática
- Ingeniería inversa
- Análisis de malware
- Programación orientada a eventos
- Detección de keyloggers
- Monitoreo de actividad
- Automatización de reportes

---

## Limitaciones actuales

- Dependiente de Windows (`win32gui`)
- Manejo parcial de teclas especiales
- Credenciales configuradas manualmente
- Sin cifrado del archivo generado
- No implementa almacenamiento seguro
- Uso de archivo plano (`txt`)

---

## Posibles mejoras

- Variables de entorno
- Soporte multiplataforma
- Exportación JSON o CSV
- Registro estructurado
- Interfaz gráfica
- Cifrado del archivo
- Sistema de configuración externo
- Modo demostración sin SMTP
- Persistencia mediante base de datos

---

## Consideraciones de seguridad

Antes de publicar el proyecto:

- Eliminar credenciales reales
- No subir contraseñas al repositorio
- Agregar `.gitignore`
- Excluir archivos temporales

Ejemplo:

```gitignore
log.txt
.env
__pycache__/
*.pyc
```

---

## Licencia

Proyecto distribuido únicamente con fines educativos y de investigación.

El uso indebido del software es responsabilidad exclusiva del usuario.