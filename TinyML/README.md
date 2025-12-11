# 🤖 Introducción a TinyML con ESP8266 y Edge Impulse

<div align="center">

![TinyML Banner](https://img.shields.io/badge/TinyML-Machine%20Learning%20on%20Edge-blue?style=for-the-badge&logo=tensorflow)
![ESP8266](https://img.shields.io/badge/ESP8266-IoT%20Platform-red?style=for-the-badge&logo=espressif)
![Edge Impulse](https://img.shields.io/badge/Edge%20Impulse-MLOps-green?style=for-the-badge)

### MOOC | Reconocimiento de Imágenes en Sistemas Embebidos

[🚀 Comenzar](#-getting-started) •
[📖 Contenido](#-contenido-del-curso) •
[💻 Requisitos](#-requisitos) •
[🛠️ Setup](#️-configuración-del-entorno) •
[📺 Recursos](#-recursos-adicionales)

</div>

---

## 🌟 ¿Qué es TinyML?

**TinyML** (Tiny Machine Learning) es la intersección entre **Machine Learning** e **IoT** que permite ejecutar modelos de inteligencia artificial directamente en **microcontroladores** con recursos extremadamente limitados.

### ¿Por qué TinyML?

- ⚡ **Ultra bajo consumo**: Operación con **milivatios** de potencia
- 🔒 **Privacidad por diseño**: Los datos nunca salen del dispositivo
- 🚀 **Latencia mínima**: Respuestas en **< 10 ms**
- 💰 **Costo accesible**: Hardware desde **$2-5 USD**
- 🌍 **Sin conectividad**: Funciona **100% offline**

---

## 🎯 Objetivos del Curso

Al completar este MOOC, serás capaz de:

✅ Comprender los fundamentos de TinyML y sus aplicaciones  
✅ Configurar y programar ESP8266 para proyectos IoT  
✅ Capturar y preparar datasets de imágenes optimizados  
✅ Entrenar modelos de visión por computadora con Edge Impulse  
✅ Optimizar modelos para dispositivos con recursos limitados  
✅ Desplegar modelos ML en microcontroladores reales  

---

## 📚 Contenido del Curso

### 📅 Semana 1: Fundamentos de TinyML y ESP8266
**Duración:** 6-8 horas 

<details>
<summary><b>Ver contenido detallado</b></summary>

#### 📊 Presentación (20 slides)
- ¿Qué es TinyML?
- Casos de uso reales en industria
- Cloud ML vs Edge ML vs TinyML
- Arquitectura ESP8266: capacidades y limitaciones
- Ecosistema de herramientas
- Configuración del entorno

#### 🔨 Guía Práctica 1
**Objetivo:** Configurar entorno de desarrollo completo

**Aprenderás a:**
- Instalar Arduino IDE y soporte ESP8266
- Configurar drivers USB (CH340/CP2102)
- Cargar tu primer sketch (Blink LED)
- Verificar conectividad WiFi
- Crear cuenta en Edge Impulse

**Entregables:**
- 4 screenshots de configuración exitosa
- Respuestas a 5 preguntas de reflexión

📁 **Archivos:**
- [`📊 Presentacion_Semana1.pptx`](./presentaciones/Semana1_Fundamentos_TinyML.pptx)
- [`📘 Guia_Practica_1.docx`](./guias/Guia_Practica_1_Configuracion_Entorno.docx)
- [`💻 Código ejemplo`](./codigo/semana1/)

</details>

---

### 📅 Semana 2: Edge Impulse y Procesamiento de Imágenes
**Duración:** 8-10 horas 

<details>
<summary><b>Ver contenido detallado</b></summary>

#### 📊 Presentación (20 slides)
- Arquitectura de Edge Impulse
- Pipeline completo de ML (Data → Training → Deploy)
- Captura y gestión de datasets
- Data augmentation para robustez
- Preprocesamiento de imágenes
- Transfer learning con MobileNet

#### 🔨 Guía Práctica 2
**Objetivo:** Entrenar tu primer modelo de clasificación de imágenes

**Aprenderás a:**
- Planificar un proyecto de clasificación (3 clases)
- Capturar dataset con variabilidad adecuada
- Configurar data augmentation
- Entrenar modelo con transfer learning
- Evaluar performance y matriz de confusión
- Optimizar para ESP8266

**Entregables:**
- Reporte PDF (máximo 4 páginas)
- Link público de proyecto Edge Impulse
- 5 preguntas de análisis

📁 **Archivos:**
- [`📊 Presentacion_Semana2.pptx`](./presentaciones/Semana2_EdgeImpulse_Procesamiento.pptx)
- [`📘 Guia_Practica_2.docx`](./guias/Guia_Practica_2_Dataset_Modelo.docx)
- [`💻 Código ejemplo`](./codigo/semana2/)
- [`🖼️ Dataset ejemplo`](./datasets/ejemplo/)

</details>

---

### 📅 Semana 3: Optimización y Cuantización de Modelos
**Duración:** Próximamente

📁 **Estado:** 🚧 En desarrollo

---

### 📅 Semana 4: Deployment y Proyecto Final
**Duración:** Próximamente

📁 **Estado:** 🚧 En desarrollo

</details>

---

## 💻 Requisitos

### 🔧 Hardware
| Componente | Especificación | Precio Aprox. |
|------------|----------------|---------------|
| **Microcontrolador** | ESP8266 (NodeMCU / Wemos D1 Mini) | $3-7 USD |
| **Cable USB** | Micro-USB o USB-C (según modelo) | $2-5 USD |
| **Cámara** (opcional) | Webcam o smartphone para captura | - |

> 💡 **Recomendación:** NodeMCU ESP8266 es ideal para comenzar debido a su precio accesible y gran comunidad.

### 💾 Software
- **Sistema Operativo:** Windows 10+, macOS 10.14+, o Linux (Ubuntu 20.04+)
- **Arduino IDE:** 1.8.19+ o Arduino IDE 2.0+
- **Node.js:** 14.x o superior (para Edge Impulse CLI)
- **Drivers USB:** CH340 o CP2102 (según el chip del ESP8266)
- **Navegador:** Chrome, Firefox, o Edge (para Edge Impulse Studio)

### 🌐 Cuentas Online
- ✅ **Edge Impulse** (gratuita): [Registrarse](https://studio.edgeimpulse.com/signup)
- ✅ **GitHub** (opcional): Para compartir proyectos

---

## 🛠️ Configuración del Entorno

### 🚀 Quick Start (5 minutos)

```bash
# 1. Clonar este repositorio
git clone https://github.com/tu-usuario/tinyml-esp8266-course.git
cd tinyml-esp8266-course

# 2. Instalar Edge Impulse CLI
npm install -g edge-impulse-cli

# 3. Verificar instalación
edge-impulse-daemon --version
```

### 📋 Guía Completa de Setup

<details>
<summary><b>1️⃣ Instalar Arduino IDE</b></summary>

1. Descarga desde [arduino.cc/software](https://www.arduino.cc/en/software)
2. Instala según tu sistema operativo
3. Abre Arduino IDE
4. Ve a `Archivo` → `Preferencias`
5. En "URLs Adicionales de Gestor de Tarjetas", agrega:
   ```
   http://arduino.esp8266.com/stable/package_esp8266com_index.json
   ```
6. Ve a `Herramientas` → `Placa` → `Gestor de tarjetas`
7. Busca "esp8266" e instala "esp8266 by ESP8266 Community"

✅ **Verificación:** Deberías ver "ESP8266 Boards" en el menú de placas

</details>

<details>
<summary><b>2️⃣ Instalar Drivers USB</b></summary>

**Para Windows:**
- CH340: [Descargar driver](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers)
- CP2102: [Descargar driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)

**Para macOS:**
- Drivers similares, puede requerir permitir en "Seguridad y Privacidad"

**Para Linux:**
- Usualmente ya incluidos. Si no:
  ```bash
  sudo apt-get install brltty
  sudo usermod -a -G dialout $USER
  ```

✅ **Verificación:** Conecta ESP8266 y verifica que aparece puerto COM/ttyUSB

</details>

<details>
<summary><b>3️⃣ Configurar Edge Impulse</b></summary>

```bash
# Instalar Node.js (si no está instalado)
# Visita: https://nodejs.org/

# Instalar Edge Impulse CLI
npm install -g edge-impulse-cli

# Verificar instalación
edge-impulse-daemon --version
edge-impulse-data-forwarder --version

# Login (opcional, útil para CLI)
edge-impulse-login
```

✅ **Verificación:** Puedes hacer login en [studio.edgeimpulse.com](https://studio.edgeimpulse.com)

</details>

---

## 🎓 Metodología de Enseñanza

### 🎯 Enfoque Práctico ("Learning by Doing")

Cada semana sigue esta estructura:

1. **📊 Presentación Teórica** 
   - Conceptos fundamentales
   - Casos de uso reales
   - Best practices de la industria

2. **💻 Laboratorio Práctico** (Guía paso a paso)
   - Implementación hands-on
   - Troubleshooting detallado
   - Checkpoints de verificación

3. **🔍 Reflexión y Análisis**
   - Preguntas críticas
   - Comparación de resultados
   - Documentación del proceso

4. **🚀 Proyecto Integrador**
   - Aplicación de conocimientos
   - Portfolio demostrable
   - Feedback de comunidad

---

## 📺 Recursos Adicionales

### 📚 Documentación Oficial
- [ESP8266 Arduino Core](https://arduino-esp8266.readthedocs.io/)
- [Edge Impulse Docs](https://docs.edgeimpulse.com/)
- [TensorFlow Lite Micro](https://www.tensorflow.org/lite/microcontrollers)

### 🎥 Video Tutoriales
- [Canal YouTube: TinyML Foundation](https://www.youtube.com/@tinyML)
- [Curso Harvard CS249r: TinyML](https://sites.google.com/g.harvard.edu/tinyml)

### 📖 Lecturas Recomendadas
- **Libro:** "TinyML: Machine Learning with TensorFlow Lite" (O'Reilly)
- **Paper:** "MobileNets: Efficient Convolutional Neural Networks" (Howard et al.)
- **Paper:** "EfficientNet: Rethinking Model Scaling" (Tan & Le)

### 🌐 Comunidades
- [Edge Impulse Forum](https://forum.edgeimpulse.com/)
- [ESP8266 Community](https://www.esp8266.com/)
- [r/TinyML (Reddit)](https://www.reddit.com/r/TinyML/)
- [TinyML Discord](#) (próximamente)

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Aquí hay algunas formas de contribuir:

### 🐛 Reportar Bugs
Encontraste un error? [Abre un issue](../../issues)

### 💡 Sugerir Mejoras
Tienes ideas para mejorar el curso? [Inicia una discusión](../../discussions)

### 📝 Compartir tu Proyecto
Completa el curso? Comparte tu proyecto final:
1. Fork este repositorio
2. Crea una carpeta en `proyectos/[tu-nombre]/`
3. Incluye README con descripción, fotos y video demo
4. Envía un Pull Request

### 🌟 Mejores Proyectos

Próximamente showcasearemos los mejores proyectos aquí!

---

## ❓ FAQ (Preguntas Frecuentes)

<details>
<summary><b>¿Necesito experiencia previa en ML?</b></summary>

No es necesario. El curso comienza desde cero y explica todos los conceptos fundamentales. Experiencia en programación básica (Python/C++) es útil pero no obligatoria.

</details>

<details>
<summary><b>¿El ESP8266 es la mejor opción para TinyML?</b></summary>

El ESP8266 es excelente para **aprender** TinyML debido a su bajo costo y gran comunidad. Para proyectos de producción con visión por computadora, considera ESP32-CAM (incluye cámara) o microcontroladores más potentes como STM32 o nRF52.

</details>

<details>
<summary><b>¿Puedo usar otro microcontrolador?</b></summary>

Sí! Los conceptos se aplican a cualquier MCU. Edge Impulse soporta: Arduino Nano 33 BLE, STM32, Nordic nRF52, Raspberry Pi Pico, y más. Solo ajusta la configuración de pines y memoria.

</details>

<details>
<summary><b>¿Cuánto tiempo toma completar el curso?</b></summary>

- **Mínimo:** 36-45 horas (siguiendo solo las guías)
- **Recomendado:** 50-60 horas (incluyendo exploración y proyecto final)
- **Ritmo sugerido:** 10-15 horas/semana durante 4 semanas

</details>

<details>
<summary><b>¿El curso tiene certificación?</b></summary>

Este es un curso de código abierto sin certificación oficial. Sin embargo, al completarlo tendrás un portfolio demostrable de proyectos TinyML.

</details>

<details>
<summary><b>¿Hay soporte para dudas?</b></summary>

Usa las [Discusiones de GitHub](../../discussions) para preguntas. La comunidad y colaboradores responderán. Para bugs técnicos, abre un [issue](../../issues).

</details>

---

## 📊 Roadmap del Proyecto

### ✅ Fase 1: Fundamentos (Completada)
- [x] Estructura de 4 semanas
- [x] Presentación Semana 1 
- [x] Presentación Semana 2 
- [x] Guía Práctica 1
- [x] Guía Práctica 2
- [x] Código ejemplo Semana 1
- [x] README principal

### 🚧 Fase 2: Contenido Avanzado (En progreso)
- [ ] Presentación Semana 3
- [ ] Presentación Semana 4
- [ ] Guía Práctica 3
- [ ] Guía Práctica 4
- [ ] Código ejemplo Semanas 3-4
- [ ] Datasets de ejemplo

### 🚧 Fase 3: Recursos Multimedia (En progreso)
- [ ] Video tutoriales
- [ ] Live coding sessions
- [ ] Webinars Q&A
- [ ] Casos de estudio detallados

### 🚧 Fase 4: Comunidad (En progreso)
- [ ] Foro dedicado
- [ ] Discord server
- [ ] Competencia de proyectos
- [ ] Certificación community-driven

---

## 📜 Licencia

Este proyecto está bajo licencia **MIT** - ver [LICENSE](LICENSE) para más detalles.

Eres libre de:
- ✅ Usar este material para aprender
- ✅ Modificar y adaptar para tus necesidades
- ✅ Compartir con otros estudiantes
- ✅ Usar en contextos educativos y comerciales

Con la única condición de:
- 📝 Dar atribución al proyecto original

---

## 👨‍💻 Autor & Créditos

**Desarrollado por:** [Pablo David Minango Negrete]  
**Institución:** [Instituto Universitario Rumiñahui]  
**Contacto:** [pablo.minango@ister.edu.ec]

### Agradecimientos

- Edge Impulse por su excelente plataforma
- ESP8266 Community por su documentación
- TinyML Foundation por promover el campo
- Todos los contribuidores de este proyecto

---

