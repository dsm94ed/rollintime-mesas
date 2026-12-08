🎲 Roll-In-Time — Mini Web de Pedidos y Gestión

Aplicación web ligera de una sola página (index.html) diseñada para Roll-In-Time, un emprendimiento peruano dedicado a experiencias de juegos de rol y mesas de fantasía (presenciales en Lima y virtuales). Permite a los clientes armar su pedido con cálculo automático en soles y enviarlo directamente por WhatsApp, además de incluir un panel local para la emprendedora.

✨ Funcionalidades Principales

Catálogo de 5 Servicios (Tarifa por hora):

Paquete Starter: S/ 25.00 / h

Paquete One-Shot: S/ 40.00 / h

Campaña del Aventurero: S/ 100.00 / h

Campaña Maestro del Calabozo: S/ 150.00 / h

Dungeon Master: S/ 200.00 / h

Carrito Dinámico en Soles: Selector de cantidad de horas por servicio, cálculo automático de subtotales y opción para quitar ítems antes de confirmar.

Modalidad y Tarifas por Distrito (Lima):

Virtual: S/ 0.00 adicional.

Presencial: Recargo fijo según distrito seleccionado (Lince: S/ 7, Pueblo Libre: S/ 8, Surco: S/ 10, San Miguel: S/ 10).

Validación de Datos en el Navegador:

Nombre completo (mínimo 3 caracteres).

Celular peruano válido (9 dígitos exactos iniciando en 9).

Fecha de entrega o sesión (bloquea fechas anteriores al día actual).

Dirección o plataforma virtual obligatoria.

Envío Directo por WhatsApp: Al confirmar, guarda el pedido localmente y abre https://wa.me/51987654321 con el resumen estructurado listo para enviar.

Almacenamiento Local (localStorage): Guarda todos los pedidos en el navegador del dispositivo sin depender de servidores externos e incluye 3 pedidos de ejemplo precargados (Camila Rojas, Juan Boza y Valeria Mendoza).

Panel de la Emprendedora:

Acceso protegido con clave de demostración (rollintime26).

Indicadores clave: total de pedidos registrados y monto total vendido en soles.

Tabla de historial completo y botón Exportar CSV compatible con Excel (con codificación UTF-8).

🚀 Cómo Usar y Probar

No requiere instalación, Node.js, bases de datos ni conexión a un servidor backend:

Descarga el archivo index.html en tu computadora o celular.

Haz doble clic sobre index.html (o ábrelo con Chrome, Safari o Edge).

Para probar como cliente: Selecciona uno o más servicios en la pestaña Hacer Pedido, indica las horas, completa el formulario y pulsa Enviar pedido por WhatsApp.

Para probar como emprendedora: Cambia a la pestaña Panel Emprendedora, ingresa la clave rollintime26 y revisa la tabla de pedidos o descarga el archivo .csv.

🛠️ Tecnologías Utilizadas

HTML5 semántico (estructura accesible y adaptable a pantallas móviles).

CSS3 puro (variables CSS, diseño mobile-first con paleta blanco hueso, rojo carmesí y dorado, sin frameworks externos).

JavaScript Vanilla (ES6+) (manejo del DOM, validaciones, localStorage y generación de archivos CSV).

⚠️ Nota de Seguridad

La clave de acceso al panel (rollintime26) y el almacenamiento mediante localStorage están pensados únicamente para uso local y demostración rápida desde el dispositivo del dueño del negocio. No constituyen un sistema de autenticación ni seguridad real para entornos públicos con múltiples usuarios.
