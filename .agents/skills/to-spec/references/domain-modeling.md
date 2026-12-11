# Modelar un dominio

- Extraé el vocabulario de contratos, consumidores, datos y código. Para términos con significados distintos, identificá quién los usa y en qué contexto.
- Dibujá conceptos, identidad, relaciones y responsables de cambiar datos. Solo distinguí entidades o valores si afecta comportamiento, persistencia o comparación.
- Escribí invariantes como condiciones que deben sostenerse antes y después de cada operación. Para ciclos de vida, tabulá estado inicial, disparador, precondición, estado final y efectos; incluí transiciones rechazadas.
- Revisá duplicados y reintentos, concurrencia, datos previos, expiración y fallos parciales donde apliquen. Contrastá ejemplos con consumidores y persistencia para encontrar inconsistencias. Pasá a la especificación las reglas observables y lo que siga por decidir.
- Usá el modelo más simple que represente el comportamiento. Evaluar límites entre sistemas o comparar topologías es trabajo de arquitectura y puede delegarse en `architect` cuando corresponda.
