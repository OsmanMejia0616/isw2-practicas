

\# ADR-001: Decisión de arquitectura del sistema



\- \*\*Estado:\*\* Aceptado

\- \*\*Fecha:\*\* 30/11/2026

\- \*\*Decisión:\*\* Monolito modular



\## 1. Contexto



Se necesita definir una arquitectura de software para desarrollar un sistema web de gestión de ventas. El sistema debe permitir organizar sus componentes, facilitar el mantenimiento y permitir futuras mejoras.



Se busca una solución sencilla de desarrollar y administrar, considerando el alcance académico del proyecto.



\## 2. Opciones consideradas



\### Opción 1: Monolito modular



Consiste en desarrollar una sola aplicación organizada en módulos independientes, como usuarios, productos, ventas y reportes.



Ventajas:

\- Fácil desarrollo y despliegue.

\- Menor complejidad de infraestructura.

\- Facilita el mantenimiento mediante módulos.



Desventajas:

\- Los módulos comparten el mismo entorno de ejecución.

\- Puede crecer en complejidad si no se mantiene una buena organización.



\### Opción 2: Microservicios



Consiste en dividir el sistema en servicios independientes que se comunican entre sí.



Ventajas:

\- Escalabilidad independiente.

\- Separación de responsabilidades.

\- Permite utilizar diferentes tecnologías.



Desventajas:

\- Mayor complejidad de desarrollo.

\- Requiere administrar múltiples servicios.

\- Mayor costo de infraestructura.



\### Opción 3: Serverless



Consiste en ejecutar funciones bajo demanda mediante servicios administrados en la nube.



Ventajas:

\- No requiere administrar servidores.

\- Escalabilidad automática.

\- Pago según consumo.



Desventajas:

\- Dependencia de proveedores externos.

\- Posibles limitaciones de ejecución.

\- Mayor complejidad en algunos procesos de integración.



\## 3. Decisión



Se selecciona la arquitectura de monolito modular porque permite desarrollar el sistema de gestión de ventas de manera sencilla, organizada y económica.



Además, permite separar las funcionalidades en módulos sin introducir la complejidad de administrar múltiples servicios.



\## 4. Consecuencias



\### Positivas

\- Desarrollo más rápido.

\- Menor costo de infraestructura.

\- Código organizado por módulos.

\- Facilidad para realizar pruebas y mantenimiento.



\### Negativas

\- La aplicación se despliega como una sola unidad.

\- El crecimiento del sistema puede requerir una futura reorganización.

\- Los módulos comparten recursos de ejecución.



\## 5. Diagrama de arquitectura



```mermaid

flowchart TD

&#x20;   A\[Usuario] --> B\[Aplicación Web]

&#x20;   B --> C\[Backend Monolítico]

&#x20;   C --> D\[Módulo de Usuarios]

&#x20;   C --> E\[Módulo de Productos]

&#x20;   C --> F\[Módulo de Ventas]

&#x20;   C --> G\[Módulo de Reportes]

&#x20;   D --> H\[(Base de Datos)]

&#x20;   E --> H

&#x20;   F --> H

&#x20;   G --> H

```



