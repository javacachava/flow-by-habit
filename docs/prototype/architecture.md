# Arquitectura

```mermaid
flowchart LR
  U[React: editor e historial ES/EN] --> C[React Flow: lienzo y conectores]
  U --> A[Lista e inspector accesibles]
  C --> D[Dominio validado: nodos y DAG]
  A --> D
  D --> L[localStorage local de ejemplo]
  D --> P[Vista previa de ruta sin efectos]
```

El grafo contiene un inicio manual y hasta once pasos adicionales de transformación, condición, clasificación o acción de ejemplo. La condición requiere un booleano `example`. El dominio valida JSON, unicidad, tipos, destinos y ausencia de ciclos tanto al elegir una ruta como al conectar visualmente. La vista previa camina desde el inicio, sigue la rama elegida y guarda una instantánea de la secuencia; no evalúa transformaciones, invoca IA ni ejecuta acciones.

React Flow se carga bajo demanda al abrir el editor. Si falla, la lista de pasos y el inspector siguen disponibles. Se muestran controles de zoom, minimapa en escritorio y una lista usable con teclado; la posición se guarda al soltar un nodo. El estado persistido se valida antes de usarse. La comparación de cambios observados entre pestañas no es atómica ni garantiza concurrencia. El almacenamiento no es privado ni compartido.
