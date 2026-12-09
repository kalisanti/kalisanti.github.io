# Brote — finanzas personales

**Versión 2.8.1 · 9 de diciembre de 2026**

App personal de finanzas en un único archivo (`index.html`). Funciona en iPhone y en ordenador, sin cuentas ni servidores propios.

## Contenido de la carpeta
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa (todo el código está dentro) |
| `manifest.webmanifest` | Permite instalarla como app en el móvil |
| `sw.js` | Hace que abra sin conexión; su nombre de caché lleva la versión |
| `icon*.png`, `icon.svg`, `apple-touch-icon.png` | El logo |
| `VERSION.txt` | Marcador de versión |

## Instalarla
1. Sube **toda la carpeta** a GitHub Pages (o Netlify Drop, Cloudflare Pages).
2. Abre la dirección en el móvil. iPhone: Compartir > Añadir a pantalla de inicio. Android: menú del navegador > Instalar aplicación.
3. Tras subir una versión nueva, pulsa F5 (o cierra y abre la app) para verla.

## Secciones
- **Inicio**: resumen del mes, avisos de pagos próximos, previsión y botón de ojo para ocultar importes y porcentajes.
- **Movimientos**: hoja tipo Excel (gasto, ingreso, ahorro), filtros, repetir cada mes, botón ↗ para pasar una inversión a Cartera, deshacer.
- **Plan**: reparto por bloques, presupuesto de cada mes por separado y por categoría, comparación de dos meses.
- **Patrimonio**: dinero líquido (cuenta, fondo de emergencia, colchón) calculado con tus movimientos, cartera con precios en directo, deudas, activos y gráfica de evolución.
- **Crecer**: simulador de interés compuesto y objetivos con fecha.
- **Aprender**: inversión a largo plazo, fondos indexados y ejemplos fiscales de España.
- **Calculadora**: botón en la barra superior, disponible en todas las secciones; se abre como una tarjeta redonda flotante. Tres pestañas: básica (paréntesis, %, coma decimal, teclado en ordenador), porcentajes (X % de, qué % es, variación, aumentar, descontar, añadir y quitar IVA) e interés (compuesto con aportación mensual, simple, cuota de préstamo y rentabilidad anual CAGR). «Usar resultado» lo escribe en el último campo que tocaste (por ejemplo, un importe de Movimientos); si no hay ninguno, lo copia.
- **Ajustes y Privacidad**: ver abajo.

## Ajustes del proyecto
**Idioma**: español, inglés y catalán. Por defecto usa el del navegador; lo que elijas se recuerda.

**Personalización**
- Modo: sigue el del sistema, o claro / oscuro.
- Se quitaron los selectores de estilo y paleta, el contraste alto y las flechas ▲▼: la apariencia es la predeterminada.

**Plan**
- Los porcentajes de los bloques se ajustan solos solo si pasan del 100 %, en múltiplos de 5.
- Nombres de bloques y categorías editables; reglas de categoría por palabra del concepto (se aplican antes que las de la app).
- Presupuesto independiente por cada mes.

**Dinero líquido**: al abrir Patrimonio por primera vez pide saldo de la cuenta, fondo de emergencia y colchón. Después se actualiza con tus movimientos.

**Importar movimientos** (Movimientos > Pegar desde Excel o el banco)
- Acepta texto pegado, CSV y Excel (.xlsx).
- Detecta la tabla por su cabecera (Fecha Operación, Movimiento/Concepto, Importe, o Cargo/Abono) y salta lo que haya encima.
- Nunca lee el titular, el número de cuenta ni el saldo del extracto de MyInvestor.
- Ignora filas vacías o de importe 0, omite duplicados y se puede deshacer.
- Las compras de fondos (Vanguard, iShares, indexados…) entran como ahorro.

**Importar cartera** (Patrimonio > Importar cartera): acepta CSV o Excel de MyInvestor u otra plataforma. Admite tablas de posiciones, historiales de operaciones y el Excel de movimientos de la cuenta de MyInvestor: en ese caso suma lo invertido en cada fondo (sin participaciones, así que el valor es lo aportado). Salta las líneas de titular, cuenta y saldo, que nunca se leen.

**Informes**: informe anual en .xlsx y copia de los movimientos para Excel.

**Datos y privacidad**
- Se guardan en el navegador de cada dispositivo. Sin cookies de seguimiento ni analítica.
- Dentro de Claude se sincronizan entre dispositivos; fuera, no. Para pasar datos: Ajustes > Copia > Copiar mis datos y Restaurar, o Descargar archivo.
- Los precios en directo (Alpha Vantage y similares) solo funcionan fuera de Claude y requieren tu propia clave; esa clave solo se guarda en tu dispositivo.
- Zona delicada: borrar todos los datos.

**Decisiones de diseño**: sin app nativa de iOS, sin recordatorios de copia de seguridad, decimales con coma en el iPhone.

## Avisos
Brote organiza información; no es asesoramiento financiero ni fiscal. Las decisiones y el riesgo son tuyos.

## Historial
- **2.8.1** (2026-12-09): el proyecto vuelve a llamarse Brote (el nombre Sprigwise ya tenía dominio) y estrena logo: un brote cuyas hojas forman una «B».
- **2.7.1** (2026-12-08): importador de cartera solo con MyInvestor y Otra; la categoría «Teléfono (Pepephone)» pasa a llamarse «Teléfono» (también en los datos ya guardados).
- **2.7.0** (2026-12-07): el importador de cartera lee el Excel de movimientos de MyInvestor.
- **2.6.1** (2026-12-07): la calculadora es una tarjeta redondeada por todos los lados.
- **2.6.0** (2026-12-07): calculadora con porcentajes, interés y botón para usar el resultado.
- **2.5.0** (2026-12-07): calculadora integrada.
- **2.4.1** (2026-12-06): quitados el contraste alto y las flechas ▲▼ de subida y bajada.
- **2.4.0** (2026-12-04): sin botón ±; lectura del Excel de MyInvestor; traducciones completadas; README y marcador de versión.
