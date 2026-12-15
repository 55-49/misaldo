# MiSaldo

MiSaldo es una aplicación web independiente para organizar pagos, cobros, compromisos y vencimientos personales en pesos chilenos. Su diseño adaptable permite utilizarla desde un computador, tablet o teléfono.

**[Abrir MiSaldo](https://55-49.github.io/misaldo/#espacio)**

## Funciones

- Registro de ingresos, pagos y cobros, saldo disponible acumulado y saldo proyectado con compromisos pendientes.
- Resumen mensual por fechas efectivas, recordatorios separados y sección Objetos en préstamo por persona, con fechas de devolución opcionales.
- Calculadora para dividir cuentas en partes iguales o según el consumo individual, con nombres, descuentos proporcionales, propina porcentual o fija y reparto exacto de pesos. Permite compartir el desglose y preparar pagos y cobros.
- Cobros agrupados por persona, con control individual de obligaciones pendientes y recibidas.
- Calendario, próximos vencimientos y resumen financiero.
- Catálogo de empresas y servicios, reconocimiento de marcas y búsqueda de logotipos desde referencias conocidas o dominios oficiales; selección y personalización local.
- Tarjeta de presentación de MiSaldo, enlace para compartir y acceso desde Configuración. No incluye información financiera.
- Barra inferior con cinco accesos principales en todos los formatos. En tablet y escritorio aparecen los nombres; en móvil vertical, solo los iconos. Menú lateral y accesos superiores a recordatorios y calendario.
- Exportación e importación de respaldos locales en formato JSON.
- Instalación como aplicación web progresiva (PWA) desde Configuración, acceso sin conexión al sitio tras la primera carga y opción de solicitar almacenamiento persistente.

## Organización de la interfaz

Mi espacio es el único panel principal: reúne saldo, acciones de registro, pendientes, resumen mensual y organización personal. El enlace anterior #inicio sigue siendo compatible y redirige a Mi espacio. En escritorio, Movimientos, Cobros y Resumen comparten accesos relacionados; Recordatorios, Calendario y Objetos en préstamo forman el grupo de organización. El catálogo de empresas se carga por grupos de 24 resultados.

## Navegación móvil y configuración

Mi espacio es el único panel principal. Configuración tiene su propia pantalla con apariencia, logotipos, respaldos, compartir e instalar. Se accede desde el menú lateral → Configuración. En todos los formatos hay cinco accesos principales, menú lateral y transiciones horizontales; en pantallas táctiles se puede deslizar entre las cinco secciones. El gesto de deslizar cambia exclusivamente entre las cinco secciones de la barra inferior; recordatorios y calendario tienen accesos superiores. Los títulos se mantienen en cada pantalla y los iconos se pueden pulsar.

## Uso y privacidad

La aplicación comienza sin movimientos de ejemplo. No requiere una cuenta bancaria, inicio de sesión ni servidor de base de datos. Los movimientos se guardan en el almacenamiento local del navegador. No se sincronizan automáticamente entre dispositivos; se recomienda exportar respaldos periódicos y no publicar dichos respaldos en el repositorio. El almacenamiento local no equivale a cifrado y puede perderse si se borran los datos del navegador. Los logotipos externos pueden requerir conexión a Internet y sus marcas pertenecen a sus titulares.

## Instalación

Abre el sitio directamente en Chrome, Edge o Safari, fuera de navegadores integrados de otras aplicaciones. En Configuración → Instalar, acepta la instalación cuando tu navegador lo permita; si no aparece, sigue las instrucciones de instalación o creación de acceso directo. En iPhone o iPad, utiliza Safari → Compartir → Añadir a pantalla de inicio. La aplicación instalada conserva el almacenamiento local que permita el navegador; exporta un respaldo antes de cambiar de dispositivo o navegador. Los logotipos externos pueden no aparecer sin Internet.

## Publicación

El archivo `index.html` contiene la aplicación. `manifest.webmanifest`, `sw.js` y los iconos permiten instalarla y abrirla sin conexión. La publicación se realiza mediante el flujo **Publicar MiSaldo** de GitHub Actions, configurado para la rama `main` en `.github/workflows/publicar.yml`.

---

Última actualización: 15 de diciembre de 2026.

La navegación comparte cinco accesos principales en todos los tamaños. En tablet y escritorio se muestran sus nombres en la barra flotante; en teléfono vertical se priorizan los iconos. Los gestos táctiles recorren únicamente esas cinco pantallas.

Interfaz compacta inspirada en InfoPol: encabezado con logotipo y buscador, menú lateral agrupado, cinco accesos flotantes y animaciones de contenido sin mantener la pantalla anterior visible.

El menú lateral se abre al deslizar hacia la derecha desde Mi espacio o desde el borde izquierdo, y se cierra deslizando hacia la izquierda. La interfaz aprovecha el ancho disponible con columnas adaptables y límites de lectura en pantallas grandes.

Mi espacio incluye sueldo mensual registrado como ingreso, pagos del mes, resto previsto del sueldo y opción de ocultar los dos saldos principales. Los cinco accesos inferiores tienen nombres en todos los dispositivos.

Mi espacio prioriza el sueldo mensual; el saldo acumulado se conserva en Resumen. Los pagos pueden repetirse mensualmente y las suscripciones nuevas lo sugieren por defecto. Las cuotas se generan al abrir la aplicación o regresar a ella, hasta el mes actual; no hay notificaciones del sistema en segundo plano. Se conserva el día original, ajustándolo al último día de meses cortos. Los montos se muestran con separadores de miles.

Los pagos reconocen marcas desde el concepto, sin campo de empresa separado. Los ingresos pueden repetirse mensualmente; el concepto Sueldo activa esta opción por defecto. Las listas usan filas compactas con acciones por iconos.

Mis plantas: fotos y registros de riego locales, fichas orientativas, revisiones configurables y acceso a PlantNet para identificación externa. No envía alertas con la aplicación cerrada. Cobros y préstamos admiten fechas indefinidas.

Catálogo de 42 tipos de plantas con buscador, categorías, ilustraciones genéricas y colores para flores. Se retira la carga de fotos; los registros e historiales existentes se mantienen. Las frecuencias indican revisiones de humedad.

Rutina diaria de cuidado de plantas: pendientes/listas/todas, guía de riego orientativa por especie, luz y cuidados. El riego se confirma según la humedad real; no existe una obligación de regar cada día. Historial local conservado.
