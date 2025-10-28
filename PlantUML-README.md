# PlantUML Diagramas de Arquitectura para Ayudin

Este directorio contiene diagramas PlantUML que representan la arquitectura y flujos de la aplicación Ayudin.

## Diagramas disponibles

1. **Diagrama de Componentes** (`ayudin_component_diagram.puml`): Muestra la estructura de componentes de la aplicación y sus relaciones.

2. **Diagrama de Secuencia** (`ayudin_sequence_diagram.puml`): Visualiza el flujo de interacción entre componentes durante el proceso de transcripción de audio.

3. **Diagrama de Estados** (`ayudin_state_diagram.puml`): Representa los diferentes estados de la aplicación durante el ciclo de vida de la funcionalidad de transcripción.

## Cómo visualizar los diagramas

Puedes visualizar estos diagramas de varias formas:

### Opción 1: Extensión de VS Code

1. Instala la extensión "PlantUML" para VS Code
2. Abre cualquiera de los archivos .puml
3. Presiona Alt+D para visualizar el diagrama

### Opción 2: Servidor PlantUML en línea

1. Copia el contenido de cualquier archivo .puml
2. Ve a [PlantUML Online Server](http://www.plantuml.com/plantuml/uml/)
3. Pega el contenido y visualiza el diagrama

### Opción 3: Herramientas locales

Si tienes Java instalado, puedes usar el JAR de PlantUML para renderizar los diagramas:

```
java -jar plantuml.jar ayudin_component_diagram.puml
```

## Actualización de los diagramas

Estos diagramas deberían actualizarse cuando:

1. Se agreguen nuevos componentes principales a la aplicación
2. Cambie el flujo de interacción en la funcionalidad de transcripción
3. Se modifique la gestión de estados en la aplicación

## Tecnologías representadas

Los diagramas muestran la interacción entre:

- Componentes React Native
- Servicios API (OpenAI Whisper)
- Bibliotecas nativas (Expo AV, FileSystem)
- Gestión de estados con React Hooks