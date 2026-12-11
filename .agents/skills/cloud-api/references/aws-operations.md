# Operaciones AWS

Antes de ejecutar una mutación autorizada, verificá identidad con `aws sts get-caller-identity --profile PROFILE`, cuenta y rol esperados; usá perfil y región explícitos. Aplicá las reglas de acceso del proyecto, incluidas permission boundaries y roles de ejecución; no eludas sus restricciones mediante CI/CloudFormation ni eleves permisos después de un `AccessDenied`.
