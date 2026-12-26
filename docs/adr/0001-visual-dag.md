# ADR 0001: grafo visual con vista previa sin efectos

Estado: aceptada para revisión de frontend.

Se conservaban entonces la identidad verde, el SVG de marca y la tipografía del proyecto (ver la nota de actualización al final). React Flow aporta conexiones, desplazamiento y controles visuales; el dominio propio valida los enlaces y rechaza ciclos. Un inspector con selectores ofrece la misma edición de rutas sin arrastrar. La vista previa guarda el camino y las etiquetas de cada paso, sin simular que se ejecutaron servicios. Las conexiones y el historial son solo locales.

Se consultaron las guías oficiales de [React Flow para conexiones válidas](https://reactflow.dev/api-reference/types/is-valid-connection) y [accesibilidad](https://next.reactflow.dev/learn/advanced-use/accessibility), y la documentación de [n8n sobre historial](https://docs.n8n.io/workflows/executions/all-executions/). Se adaptaron patrones generales sin copiar diseño, código o recursos propietarios.

Actualización del 24 de diciembre de 2026: la identidad visual cambió a un estudio de luz con un color fijo por tipo de paso, la marca de bifurcación con tres nodos y las fuentes Gabarito y Spline Sans Mono; la decisión técnica de este documento (React Flow, dominio propio, inspector alternativo y vista previa sin efectos) no cambió. La vista previa ahora ilumina en orden los nodos recorridos, con un anillo fijo cuando se pide movimiento reducido.
