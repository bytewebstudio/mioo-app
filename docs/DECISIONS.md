# Decisiones

Registro de decisiones aprobadas por el propietario del producto. Formato: `DEC-xxx`.

| ID | Decisión | Pregunta | Estado | Fecha |
|---|---|---|---|---|
| DEC-001 | Usar `bytewebstudio/mioo-app` como repositorio central y fuente de verdad. | Q-001 | Aprobado | 2026-12-19 |
| DEC-002 | Sin licencia: todos los derechos reservados. No se añade archivo LICENSE. | Q-002 | Aprobado | 2026-12-19 |
| DEC-003 | Repositorio público durante el desarrollo (cambio realizado por Carlos). | Q-003 | Aprobado | 2026-12-19 |
| DEC-004 | Solo rama `main`, con commits directos y sin pull requests. | Q-004 | Aprobado | 2026-12-19 |
| DEC-005 | Carlos aprueba el contenido en el chat; después se sube directamente a `main` y se le pasa el enlace al commit. | Q-005 | Aprobado | 2026-12-19 |
| DEC-006 | Crear la estructura documental del brief en el repositorio. | Q-006 | Aprobado | 2026-12-19 |
| DEC-007 | Cerrar la Fase 0 (Preparación) y pasar a la Fase 1 (Descubrimiento). | — | Aprobado | 2026-12-19 |
| DEC-008 | Producto comercial, validado primero por Carlos en uso propio. Si funciona, se venderá en Android; iOS solo si tiene éxito. | Q-007 | Aprobado | 2026-12-19 |
| DEC-009 | Carlos dispone de Android e iPhone: la validación personal se hará primero en Android y después en iPhone. | Q-008 | Aprobado | 2026-12-19 |
| DEC-010 | Primera versión solo en español, preparada para añadir idiomas después mediante ficheros de traducción. | Q-009 | Aprobado | 2026-12-19 |
| DEC-011 | La primera versión se centra solo en el Vestidor. El inventario del hogar y otras funciones quedan para el futuro, sin aprobar ni planificar. | Q-010 | Aprobado | 2026-12-19 |
| DEC-012 | En la primera versión las prendas se añaden con foto y datos introducidos a mano, sin IA. | Q-011 | Aprobado | 2026-12-19 |

## Detalle y consecuencias

### DEC-002 · Sin licencia
Que el repositorio sea público no concede permisos de uso, copia ni distribución a terceros.

### DEC-003 · Repositorio público
Consecuencias: cualquiera puede ver el código, la documentación y los planes. Nunca se suben secretos, datos personales ni fotografías reales. Permite usar la protección de ramas de GitHub sin coste.

### DEC-004 · Solo `main`, sin pull requests
Riesgo aceptado: no hay revisión previa antes de que un cambio llegue a `main`. Mitigación: cada commit cita su identificador (REQ, DEC o TASK) y se anota en el CHANGELOG, para poder localizar y revertir cualquier cambio.

### DEC-008 · Uso y estrategia de lanzamiento
Etapas: 1) uso propio de Carlos para validar el producto; 2) si funciona y le convence, venta en Android; 3) iOS solo si tiene éxito comercial. La validación personal se hará primero en Android y después en iPhone (DEC-009).

### DEC-010 · Idiomas
Cada texto de la app tendrá un identificador. Habrá un fichero por idioma con las traducciones de esos identificadores, y la app cargará el fichero del idioma que elija el usuario. El formato y la tecnología no se eligen hasta la Fase 4.

### DEC-011 · Alcance de la primera versión
Motivo indicado por Carlos: el Vestidor es lo que previsiblemente venderá más. El inventario del hogar y el resto de funciones no forman parte de la primera versión y no están aprobados ni planificados; podrán valorarse en el futuro.

### DEC-012 · Alta de prendas sin IA
Si la app tiene éxito, se podrá añadir IA más adelante. Es una mejora futura, todavía **no aprobada**. Conviene que la arquitectura no cierre esa puerta.

### DEC-005 · Política de aprobación
La organización del código se decidirá en la Fase 4, porque depende de la tecnología.
