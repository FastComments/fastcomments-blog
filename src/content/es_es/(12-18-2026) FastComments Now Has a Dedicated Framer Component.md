[category:Integrations]
[category:Features]

###### [postdate]
# [postlink]FastComments ahora tiene un componente dedicado de Framer[/postlink]

{{#unless isPost}}
FastComments ahora es un componente gratuito en el Framer Marketplace. Suéltalo en una página o una plantilla CMS, establece tu Tenant ID en el panel de propiedades y publica. El componente se ajusta al hilo de comentarios y no hay código que pegar.
{{/unless}}

{{#isPost}}

### Novedades

FastComments ahora tiene un componente nativo de código Framer para añadir comentarios a un sitio Framer. Se llama `FastComments` y está listado como un componente gratuito en el <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">Framer Marketplace</a>. Lo añades a tu proyecto, lo sueltas en una página y lo configuras desde el panel de propiedades. No se necesita código.

Antes de esto, instalar FastComments en un sitio Framer implicaba pegar un fragmento HTML en un bloque Embed. El bloque Embed de Framer tiene una altura fija y no se redimensiona automáticamente, por lo que nuestra guía anterior recomendaba el widget Streaming Chat, ya que también tiene altura fija. En su lugar, el componente se ajusta al hilo de comentarios.

### Primeros pasos

1. Abre <a href="https://www.framer.com/marketplace/components/fastcomments/" target="_blank">FastComments en el Framer Marketplace</a> y añádelo a tu proyecto. También puedes copiar la URL del componente y pegarla en el lienzo.
2. Suéltalo en una página, o en una plantilla de página de colección CMS para que cada artículo o elemento CMS obtenga su propio hilo automáticamente.
3. Establece **Tenant ID** en el panel de propiedades. Puedes encontrar el tuyo <a href="https://fastcomments.com/auth/my-account/api-secret" target="_blank">aquí</a>.
4. Añade el dominio de tu sitio a tu cuenta <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">aquí</a>.
5. Publica.

El lienzo en el editor de Framer muestra un marcador de posición estático. El widget en vivo se ejecuta en Vista previa y en el sitio publicado, así que ahí es donde debes comprobar tu trabajo.

### El panel de propiedades

Todo se configura desde el panel de propiedades:

- **Tenant ID**: tu ID de inquilino de FastComments.
- **Widget**: Comentarios o Streaming Chat.
- **Thread**: Por página, que usa la ruta de la página, o ID personalizado, que agrega un campo **Thread ID**.
- **Region**: US o EU. EU almacena tus datos en la UE.
- **Dark BG**: cambia el widget a texto claro, para secciones oscuras.
- **Locale**: por ejemplo `de_de`.

### Qué obtienes

Los comentarios se actualizan en tiempo real, sin refrescar la página. La moderación AI de primera pasada retiene el spam y el abuso en una cola de revisión corta. No hay anuncios y no vendemos datos de la audiencia. Los planes comienzan en $0.99/mes.

### Documentación

<a href="https://docs.fastcomments.com/guide-installation-framer.html" target="_blank">La guía de instalación de Framer</a> cubre la configuración. El código fuente del componente está abierto bajo la licencia MIT en <a href="https://github.com/FastComments/fastcomments-framer" target="_blank">GitHub</a>.

### Pruébalo

Hay un <a href="https://sociable-yucca-405238.framer.app/" target="_blank">ejemplo en vivo</a> en un sitio Framer publicado, si deseas verlo funcionando antes de instalar nada.

### En conclusión

Si tu sitio está construido con Framer, añade el componente desde el Marketplace, establece tu Tenant ID y publica. Como siempre, háznoslo saber a continuación si encuentras algún problema.

¡Saludos!

{{/isPost}}