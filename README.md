# Clínica Bluedental - Guinardó, Barcelona

Este es un sitio web moderno, interactivo y totalmente responsive para la **Clínica Bluedental**, ubicada en el corazón de Guinardó, Barcelona. Ha sido desarrollado como una **Single Page Application (SPA)** autocontenida de alto impacto visual.

## 🚀 Características del Proyecto

1. **Selector de Tema (Modo Claro / Oscuro)**:
   - Interruptor dinámico integrado en el Navbar superior.
   - Guardado automático de la preferencia de tema en `localStorage`.
   - Transiciones suaves en colores de fondo y texto utilizando Tailwind CSS.

2. **Asistente Virtual (Chatbot)**:
   - Widget de chat simulado interactivo que responde de forma automatizada sobre horarios, tratamientos, precios y ubicación.
   - Sistema de respuestas contextuales inteligentes con simulación de escritura ("escribiendo...").
   - Botones rápidos de sugerencia y atajos para abrir directamente el modal de reservas.

3. **Asistente de Reservas Paso a Paso (Modal "Pedir Cita")**:
   - Flujo interactivo dividido en 4 pasos para solicitar citas:
     - **Paso 1**: Selección del tratamiento deseado.
     - **Paso 2**: Selección de fecha (se generan los próximos 6 días laborables automáticamente, saltando los domingos) y hora disponible.
     - **Paso 3**: Ingreso de datos del paciente (Nombre, Teléfono, Correo Electrónico) y aceptación de privacidad.
     - **Paso 4**: Confirmación con resumen de la cita y botón directo para reconfirmar vía WhatsApp.
   - Las citas reservadas se simulan guardándose en la clave `appointments` de `localStorage`.

4. **Formulario de Contacto Avanzado**:
   - Validación completa en tiempo real del lado del cliente.
   - Efecto visual de carga ("Enviando...") al presionar el botón de envío.
   - Guardado simulado en la clave `contacts` del `localStorage`.

5. **Sistema de Notificaciones (Toasts)**:
   - Notificaciones dinámicas emergentes y auto-descartables en la esquina superior derecha para confirmar acciones del usuario (cambios de tema, formularios enviados, citas guardadas, errores).

6. **Animaciones y Efectos Premium**:
   - **Scroll-Reveal**: Los elementos aparecen con un desplazamiento ascendente suave a medida que el usuario hace scroll, gestionado con el API nativo `IntersectionObserver` de alto rendimiento.
   - **Active Navigation Links**: Resaltado automático en el menú del Navbar de la sección visualizada actualmente mediante `IntersectionObserver`.
   - **Header dinámico**: El menú superior se encoge y reduce su relleno en scroll para maximizar el área visible.
   - **Glassmorphism**: Tarjetas y paneles translúcidos que aportan un acabado elegante y moderno.

## 📁 Estructura del Proyecto

El proyecto está diseñado bajo un enfoque auto-contenido para facilitar su distribución y testeo sin necesidad de dependencias complejas:

```
bluedental/
├── index.html        # Página principal con el marcado, estilos adicionales y lógica interactiva en JavaScript.
└── README.md         # Documento con detalles e instrucciones del sitio.
```

## 🛠️ Cómo Visualizar y Probar

1. **Abrir directamente en el Navegador**:
   - Al ser una página autocontenida, simplemente haz **doble clic** sobre el archivo `index.html` para abrirlo en cualquier navegador (Chrome, Edge, Firefox, Safari).

2. **Ejecutar con Servidor Local**:
   - Si tienes instalado Python, puedes correr un servidor web local desde una terminal en esta misma carpeta:
     ```bash
     python -m http.server 8000
     ```
     Luego abre [http://localhost:8000](http://localhost:8000) en tu navegador.
   - Si usas VS Code, puedes usar la extensión **Live Server** haciendo clic derecho sobre `index.html` y seleccionando "Open with Live Server".

3. **Verificación de Datos**:
   - Abre la consola del desarrollador (`F12`), navega a la pestaña **Application** (o **Almacenamiento**) y luego a **Local Storage**. Ahí podrás comprobar cómo se guardan las citas y contactos introducidos de manera local.
