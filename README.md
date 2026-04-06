# PCChangeTracker Free

PCChangeTracker Free es una aplicación de escritorio para Windows pensada para ayudar a investigar qué cambió antes de que empezara un problema en el PC.

Cuando algo empieza a ir mal, muchas veces lo más difícil no es el fallo en sí, sino averiguar qué cambió justo antes. PCChangeTracker reduce esa investigación a ciegas detectando cambios relevantes del sistema, analizándolos según el contexto y señalando qué merece atención primero.

## Capturas

### Vista general
![Vista general](assets/screenshot_01_overview.png)

### Qué cambió justo antes
![Qué cambió justo antes](assets/screenshot_02_recent_story.png)

### Resultados y detalle
![Resultados y detalle](assets/screenshot_03_results_detail.png)

## Qué hace

PCChangeTracker Free permite:

- detectar cambios relevantes del sistema
- analizarlos según el tipo de problema investigado
- priorizar eventos por importancia y contexto
- agrupar actividad reciente en historias
- mostrar sospechosos principales
- orientar sobre qué mirar primero
- resumir actividad por fuente
- exportar un informe simple en TXT

## Para quién está pensado

Está pensado para usuarios de Windows que suelen solucionar problemas por su cuenta, especialmente:

- usuarios avanzados
- gamers de PC
- perfiles técnicos prácticos
- personas que notan rápido cuando “algo ya no va como antes”

## Casos de uso

La aplicación está enfocada en situaciones como:

- algo empezó a fallar y no sabes qué cambió
- internet o la red empezaron a ir raro
- después de instalar o actualizar algo, el sistema ya no se comporta igual
- el arranque empeoró o el PC empezó a comportarse de forma extraña
- necesitas un mejor punto de partida para investigar un problema reciente

## Qué detecta

Actualmente puede detectar cambios en estas fuentes:

- **Startup**
  - nuevas entradas de inicio

- **Network**
  - cambios en DNS
  - nuevos adaptadores
  - adaptadores que ya no aparecen

- **Windows Update**
  - nuevas actualizaciones detectadas

- **Software**
  - software nuevo instalado
  - software que ya no aparece instalado

- **Driver**
  - nuevos controladores detectados
  - controladores que ya no aparecen

- **Service**
  - nuevos servicios
  - servicios que ya no aparecen
  - cambios en modo de inicio
  - cambios en cuenta de inicio
  - cambios en ruta binaria
  - cambios en tipo de servicio

## Qué no hace

PCChangeTracker Free **no** intenta:

- reparar automáticamente problemas
- revertir cambios del sistema
- actuar como antivirus o EDR
- monitorizar todo Windows continuamente en tiempo real
- garantizar causalidad exacta
- sustituir herramientas de soporte avanzadas o de administración empresarial

Su objetivo no es arreglar por ti el sistema, sino ayudarte a investigar **qué cambió antes del problema** y darte un mejor punto de partida.

## Cómo funciona

La app sigue un flujo sencillo:

1. actualiza cambios del sistema
2. analiza los eventos detectados dentro de una ventana temporal
3. organiza los cambios por prioridad
4. agrupa actividad reciente en historias
5. muestra sospechosos principales
6. orienta sobre qué mirar primero
7. permite exportar un informe simple

## Tipos de análisis disponibles

Puedes analizar los cambios según distintos contextos:

- **Vista general**
- **Red / Internet**
- **Tras instalación o actualización**
- **Arranque / comportamiento raro**

## Qué muestra el análisis

El análisis actual incluye:

- resumen general
- sospechosos principales
- qué mirar primero
- qué mirar después
- resumen por fuente
- historias de cambios recientes
- lista de resultados agrupados
- detalle completo del evento o grupo
- exportación de informe en TXT

## Exportación

La versión Free incluye exportación simple de informe en formato TXT.

El informe puede incluir:

- contexto del análisis
- resumen general
- sospechosos principales
- qué mirar primero / después
- historias recientes
- eventos prioritarios

## Requisitos

- Windows
- Python 3.11 para ejecución en desarrollo
- ejecutable disponible en la sección de Releases

## Ejecutar en desarrollo

Desde la raíz del proyecto:

```bash
python -m app.main

Si usas el lanzador de Windows:

py -m app.main
Empaquetado Windows

El ejecutable se genera con PyInstaller:

python -m PyInstaller --noconfirm --windowed --name PCChangeTracker app/main.py
Arquitectura

El proyecto está organizado por capas para mantener separadas las responsabilidades principales:

collectors
normalizers
storage
analysis
services
ui

Estructura principal:

app/
  analysis/
  collectors/
  domain/
  normalizers/
  services/
  storage/
  ui/
  utils/
data/
tests/
assets/
Tests

El proyecto incluye tests automáticos con pytest para cubrir partes importantes del comportamiento, incluyendo:

scoring
reason builder
normalizers principales
story builder
repositorio y limpieza
Estado actual

PCChangeTracker Free v1.1 se considera una versión funcional y usable para validar utilidad real.

Incluye:

detección de cambios en múltiples fuentes
persistencia local
análisis contextual
historias de actividad reciente
sospechosos principales
orientación de investigación
exportación simple
ejecutable para Windows
Limitaciones actuales

Algunas limitaciones actuales:

no todos los cambios del sistema implican una causa real del problema
algunas fuentes, especialmente service, pueden seguir generando más ruido del ideal en determinados entornos
el valor de la app está en orientar la investigación, no en probar causalidad exacta
está pensada para Windows y para uso local
Feedback

Esta versión Free está pensada para validar utilidad real.

Si la pruebas y detectas:

casos en los que ayuda de verdad
situaciones en las que mete demasiado ruido
partes confusas
mejoras que te gustaría ver

ese feedback es especialmente útil para decidir la evolución futura del producto.

Mensaje clave

PCChangeTracker Free no intenta decirte con certeza absoluta cuál es la causa del problema.

Intenta ayudarte a responder mejor esta pregunta:

¿Qué cambió justo antes de que mi PC empezara a ir mal, y por dónde merece la pena empezar a mirar?