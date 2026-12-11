# AWS y OIDC

Inspeccioná roles, trust policies, permisos y permission boundaries disponibles sin extraer secretos. Preferí OIDC a credenciales AWS estáticas cuando sea adecuado; comprobá `aud` y `sub` restringidos al repositorio y rama o environment previstos. `id-token: write` habilita solicitar el token, no define los permisos AWS; concedelo solo al job que lo necesita.

No asumas cuenta, región, rol ni acceso. Respetá IAM y boundaries existentes; si faltan datos, identificá lo pendiente. Una permission boundary limita permisos y no los concede: revisá también políticas efectivas, `iam:PassRole`, roles de ejecución y posibles elevaciones indirectas. Preparar YAML no autoriza modificar IAM, configurar el proveedor OIDC ni desplegar.
