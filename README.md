# La Casa de Vero · Boceto web

Prototipo navegable (wireframe en blanco y negro) del sitio web de **La Casa de Vero**, El Carmen de Viboral, Antioquia. Proyecto de estrategia y sistema digital de **Vástago Design Studio**.

**En línea:** [lacasadevero.estudiovastago.com](https://lacasadevero.estudiovastago.com)

---

## Estado

Boceto para revisión con La Casa de Vero. No es el sitio definitivo.

- Sin color ni fotografías definitivas: las cajas grises con una X marcan dónde va cada foto real.
- El símbolo ◆ marca datos o textos propuestos por Vástago que La Casa de Vero debe validar o reemplazar antes de publicar.
- Las notas punteadas "Para validar" explican qué falta confirmar. El botón "Ocultar notas del boceto" las esconde.
- Los formularios no envían nada: muestran cómo llegaría el mensaje por WhatsApp o cómo se arma la cotización.
- El sitio no está indexado en buscadores (`noindex`). El posicionamiento empieza con la versión de lanzamiento.

## Comentarios de revisión por bloque

El boceto trae un módulo para que La Casa de Vero comente cada sección, como los comentarios de un documento.

1. Arriba, en la barra del boceto, toque **Comentar secciones**. Cada bloque muestra un botón **Comentar**.
2. Escriba su nombre, el tipo (comentario, cambiar texto, dato a corregir, foto, quitar o agregar) y el detalle. Máximo 1.000 caracteres por comentario.
3. **Ver comentarios** muestra todos los comentarios guardados.
4. Para enviarlos a Vástago: **Descargar archivo** (un archivo .json) o **Copiar resumen**, y se envía por WhatsApp o correo.

Cómo se protege:

- Los comentarios se guardan solo en el navegador de quien comenta. No se envían a ningún servidor ni quedan en este repositorio público.
- Todo se guarda y se muestra como texto plano: se eliminan etiquetas y caracteres de control, y nunca se ejecuta lo que se escribe.
- El archivo de comentarios no se sube a este repositorio (bloqueado en `.gitignore`), porque puede contener información de la clienta.

Cómo se usan: Vástago recibe el archivo, prepara un informe con cada comentario, lo evalúa y aplica los cambios solo después de la aprobación de Andrés.

## Hitos del proyecto

| Hito | Fecha |
|---|---|
| Página web y página de la ruta en línea | 8 de enero de 2027 |
| Sistema de marca y menú | 29 de enero de 2027 |
| Entrega final | 24 de marzo de 2027 |

## Qué contiene el boceto

| Sección | Qué muestra |
|---|---|
| Inicio | Índice de servicios, datos clave, por qué la casa, Verónica Gómez, Diario de Montaña y cómo llegar |
| Restaurante | Menú de Montaña en cuatro tiempos, temporadas, Menú para degustar y cómo llegar desde el parque |
| Empresas y eventos | Servicios de Mesa Madre, proceso, formulario y cotización generada con impuestos separados |
| Rutas | Los Caminos y la página de la ruta "Sabores e historias del territorio" con mapa esquemático |
| Talleres | El Fogón |
| Despensa | Tienda con carrito, armador de anchetas con descuento por combo y puntos de recogida |
| Diario de Montaña | Blog con un artículo completo |
| Verónica Gómez | Trayectoria, Red de Cocineras Tradicionales, Escuelas Campesinas de Cocina y prensa |
| Slow Food en la casa | Qué significan bueno, limpio y justo en la práctica |
| Legales | Aviso de privacidad, tratamiento de datos, condiciones de reserva y términos de uso (borradores para revisión) |

## Estructura

```
├── index.html   Boceto web completo (una sola página con navegación interna)
├── CNAME        Dominio: lacasadevero.estudiovastago.com
└── README.md
```

El archivo es autónomo: estilos y scripts van dentro. Las tipografías (Fraunces e Inter) se cargan desde Google Fonts.

## Cómo se actualiza

1. Reemplaza `index.html`.
2. Haz commit en la rama `main` con la fecha y el detalle de lo que cambió.
3. GitHub Pages publica en 1 o 2 minutos. Revisa la pestaña **Actions**.
4. Abre el sitio con `Ctrl/⌘ + Shift + R` para ver la versión nueva.

## Condiciones de uso de este repositorio

Este repositorio es **público**. Todo lo que se sube aquí queda a la vista de cualquiera que tenga el enlace. La página lleva la etiqueta `noindex` para no aparecer en buscadores, pero no es privada.

Nunca se sube aquí:

- Contratos, propuestas económicas, actas ni documentos legales firmados.
- Cotizaciones reales, precios negociados con clientes o información comercial de terceros.
- Facturas, comprobantes de pago, datos bancarios, NIT o RNT reales mientras no estén aprobados para publicación.
- Contraseñas, accesos o claves de servicios (Wompi, Google, n8n, Telegram, entre otros).
- Datos personales de clientes, proveedores o cocineras.
- Insumos privados entregados por La Casa de Vero (cuestionarios, notas de voz, fotos sin autorización).

Esos documentos van en la carpeta privada compartida solo con La Casa de Vero.

Antes de cada subida se revisa que el contenido sea apto para estar en público.

## Derechos

Los textos, nombres, recetas, fotografías y marcas de La Casa de Vero pertenecen a La Casa de Vero. El diseño, la arquitectura de información y el código del boceto son de Vástago Design Studio, preparados para este proyecto.

## Contacto

**Vástago Design Studio** · Colombia
[estudiovastago.com](https://www.estudiovastago.com)

---

© 2026 Vástago Design Studio.
