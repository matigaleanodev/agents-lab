---
name: prototype
description: Probar una hipótesis técnica concreta con código local descartable cuando inspeccionar fuentes no alcanza. Usar para resolver incertidumbre antes de comprometer una implementación; no para entregar una funcionalidad.
---

# Probar una hipótesis con código

1. Escribí la hipótesis, qué observación cambiaría la decisión y qué queda fuera. Elegí el experimento más chico que represente la condición relevante. Definí de antemano qué resultado la sostiene, la refuta o deja evidencia insuficiente.
2. Aislá el código y los datos sintéticos en un destino descartable autorizado. Elegí un entorno que permita distinguir efectos del experimento y del código habitual. No le des acceso a credenciales, datos reales ni servicios externos por defecto.
3. Ejecutá la prueba y registrá condiciones, resultado observado y límites de representatividad. Si cambia una variable importante, anotala antes de comparar. Si falta una dependencia o un entorno, señalá qué parte quedó sin probar.
4. Entregá la decisión, lo aprendido y qué evidencia falta. Verificá que el trabajo descartable quede fuera del cambio entregable. Incorporarlo a producción requiere una decisión de implementación con sus contratos y verificaciones; la prueba no autoriza instalaciones globales, despliegues ni cambios externos.
