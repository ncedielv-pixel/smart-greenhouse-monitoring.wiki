![Portada del proyecto](https://copilot.microsoft.com/th/id/BCO.3158540f-89dc-40dc-93ac-f62050ac4c5e.png)

# Descripción General / Overview

Este proyecto tiene como objetivo desarrollar una aplicación web inteligente para el monitoreo de un invernadero dedicado al cultivo de rosas de exportación. La solución genera reportes hablados en lenguaje natural, utilizando tecnologías de computación cognitiva, simulación de sensores y APIs de Text-to-Speech. El sistema está diseñado para ser accesible, multilingüe y automatizado, facilitando la supervisión remota y la toma de decisiones técnicas.

> This project aims to develop an intelligent web-based application for monitoring a rose-export greenhouse. The solution generates spoken reports in natural language using cognitive computing technologies, sensor simulation, and Text-to-Speech APIs. The system is designed to be accessible, multilingual, and automated, enabling remote supervision and technical decision-making.

---

## Objetivos del Proyecto / Project Goals

- Simular la lectura de sensores ambientales: temperatura, humedad y pH del suelo.  
- Interpretar los datos mediante reglas cognitivas y generar reportes descriptivos.  
- Convertir los reportes en voz utilizando una API de Text-to-Speech.  
- Ofrecer la aplicación en dos idiomas: español e inglés.  
- Permitir el acceso remoto desde cualquier dispositivo conectado.

> - Simulate environmental sensor readings: temperature, humidity, and soil pH.  
> - Interpret data using cognitive rules and generate descriptive reports.  
> - Convert reports into voice using a Text-to-Speech API.  
> - Provide the application in two languages: Spanish and English.  
> - Enable remote access from any connected device.

---

## Navegación de la Wiki / Wiki Navigation

- [Arquitectura del Sistema](Arquitectura.md)  
- [Simulación de Sensores](SimulacionSensores.md)  
- [Multilenguaje y TTS](Multilenguaje.md)  
- [Casos de Uso](CasosUso.md)  
- [Roadmap del Proyecto](Roadmap.md)

---

## Stakeholders

| Stakeholder | Rol / Role | Interés / Interest |
|-------------|------------|--------------------|
| Gerente de Producción | Gestión del cultivo | Eficiencia y calidad |
| Ingenieros de Campo | Supervisión técnica | Acceso rápido a reportes |
| Equipo de TI | Desarrollo | Integración de APIs y sensores |
| Directores de Exportación | Comercial | Trazabilidad y transparencia |
| Clientes Internacionales | Usuario final | Información clara y multilingüe |
| Inversionistas | Financiamiento | Viabilidad y escalabilidad |

---

## Componentes del Proyecto | Project Components

- **Frontend**: React.js / Vue.js  
- **Backend**: Node.js / Python Flask  
- **Simulación de sensores**: JavaScript / Python  
- **API TTS**: Google Text-to-Speech  
- **Multilenguaje**: i18next / react-intl  
- **Infraestructura**: Google Cloud / Firebase / AWS

---

## Versión Inicial | Initial Version

- Simulación de datos de sensores  
- Reportes hablados en español e inglés  
- Interfaz web básica con selector de idioma  
- Integración con Google TTS API

---

## Cómo colaborar | How to Contribute

1. Clona el repositorio:  
   ```bash
   git clone https://github.com/<usuario>/<repositorio>.git

<head>

<img width="658" height="601" alt="Captura de pantalla 2025-10-15 203921" src="https://github.com/user-attachments/assets/5d0fdd78-a908-418c-bc7b-5ea1072f93a7" />



<body lang=ES-CO style='tab-interval:35.4pt;word-wrap:break-word'>
<!--StartFragment-->


Módulo | Descripción | Description
-- | -- | --
Simulador de sensores | Genera valores de temperatura, humedad y PH de   forma aleatoria o controlada | Generates   temperature, humidity, and pH values randomly or in a controlled manner.
Motor de Interpretación | Aplica reglas para evaluar si los valores están dentro de   rangos óptimos | Applies   rules to evaluate whether values are within optimal ranges.
Generador   de lenguaje natural | Produce frases descriptivas en español e ingles | Produces   descriptive phrases in Spanish and English.
API text-to-Speech | Convierte el texto en vox utilizando Google TTS | Converts   text to speech using Google TTS.
Interfaz web | Permite al usuario consultar el estado del   invernadero y escuchar el reporte. | Allows   users to check greenhouse status and listen to the report.



<!--EndFragment-->
</body>

</html>

## Tecnologías Utilizadas | Technologies Used

- Frontend: React.js / Vue.js

- Backend: Node.js / Python Flask

- Simulación: JavaScript / Python

- TTS API: Google Cloud Text-to-Speech

- Multilenguaje: i18next / react-intl

- Infraestructura: Firebase / Google Cloud Platform

## Comunicación entre módulos | Module Communication

graph TD
    A[Sensor Simulator] --> B[Data Interpreter]
    B --> C[Natural Language Generator]
    C --> D[Text-to-Speech API]
    D --> E[Web Interface]

This diagram shows the flow from simulated data to voice output through modular processing.




