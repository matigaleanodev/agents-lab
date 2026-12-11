---
name: technical-spike
description: Resolver una incógnita técnica mediante un ensayo local y descartable que produzca evidencia para tomar una decisión de implementación.
---

# Experimento técnico acotado

1. Definí la decisión que depende del experimento. Registrá la hipótesis, la observación que la sostiene o la descarta y qué resultado sería inconcluso. Si la documentación o una verificación existente ya responden la pregunta, usá esa evidencia.
2. Construí la porción mínima que reproduzca la condición bajo prueba. Usá datos sintéticos y un destino descartable autorizado. Mantené el experimento separado del código entregable y sin acceso innecesario a credenciales, datos reales o servicios externos.
3. Anotá el entorno, lo medido y la diferencia con el proyecto real. Si una falla del entorno impide observar la hipótesis, registrá el bloqueo y la evidencia que falta.
4. Entregá la decisión resultante o el próximo dato necesario. Verificá que el código descartable quede fuera del cambio que se publica. Integrarlo, instalar herramientas globales o desplegar requieren autorización para esas operaciones.
