# Máxima Limpieza — Sitio Web Corporativo

Sitio web responsivo desarrollado para **Máxima Limpieza**, una empresa dedicada a servicios de limpieza profesional para casas, departamentos, oficinas y locales comerciales.

## Características principales

- **Diseño 100% Responsivo:** Adaptable a dispositivos móviles, tablets y pantallas de escritorio mediante el sistema de grillas y utilidades Flexbox de Bootstrap 5.
- **Navegación Multipágina Coherente:** Encabezado unificado con indicadores visuales de página activa (`Inicio`, `Servicios`, `Contacto`) y acceso directo al cotizador.
- **Cotizador Interactivo en Tiempo Real:** Ventana emergente (`Modal`) accesible desde cualquier sección que calcula el presupuesto estimado automáticamente según el tipo de servicio, cantidad de ambientes e inclusión de insumos.
- **Catálogo y Comparativa de Planes:** Detalle visual de los planes disponibles (`Limpieza Estándar`, `Limpieza Profunda`, `Oficinas y Locales`) acompañado de una tabla comparativa de actividades incluidas.
- **Canal de Contacto y Preguntas Frecuentes:** Formulario de atención directa con confirmación visual y acordeón interactivo (`Accordion`) para resolver dudas habituales.

## Tecnologías utilizadas

- **HTML5:** Estructura semántica multipágina.
- **Bootstrap 5.3.9 (Local):** Componentes (`Cards`, `Modals`, `Accordion`, `Badges`, `Tables`) y utilidades de diseño (`Flexbox`, `Grid`, `Spacing`).
- **JavaScript (Vanilla):** Lógica dinámica para el cálculo instantáneo de cotizaciones y gestión de ventanas de confirmación.

## Estructura del proyecto

```text
maxima-limpieza/
├── bootstrap-5.3.9-dist/    # Archivos CSS y JS locales de Bootstrap 5
│   ├── css/
│   └── js/
├── index.html               # Punto de entrada con redirección automática a inicio.html
├── inicio.html              # Página principal (Hero banner, proceso en 3 pasos, cifras y testimonios)
├── servicio.html            # Catálogo de planes detallados y tabla comparativa
├── contacto.html            # Canales de atención, formulario de mensajes y FAQ
└── README.md                # Documentación del proyecto