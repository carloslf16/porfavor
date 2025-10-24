# Rafael Revelles Abogados - IRPH Landing Page

## Project Overview
Landing page optimizada para SEO para Rafael Revelles Abogados, despacho de abogados en Granada especializado en reclamaciones IRPH. 

**Dominio**: revellesabogados.es

## Project Structure
- `index.html` - HTML principal con SEO optimizado según Google Search Console Guidelines
- `styles.css` - CSS responsive con diseño mobile-first
- `script.js` - JavaScript para FAQ accordion, smooth scrolling y manejo de formularios
- `assets/favicons/` - Favicons en múltiples tamaños (PNG optimizado según Google)
- `assets/logo/` - Logo original del despacho
- `favicon.ico` - Favicon en formato ICO (16x16, 32x32, 48x48)
- `robots.txt` - Configuración para crawlers de buscadores
- `sitemap.xml` - Sitemap XML para Google Search Console
- `manifest.json` - Web App Manifest para PWA
- `server.py` - Servidor HTTP Python para desarrollo local

## Optimizaciones SEO Implementadas

### 1. **Favicon Optimizado para Google** ✅
Siguiendo las directrices de [Google Favicon Guidelines](https://developers.google.com/search/docs/appearance/favicon-in-search):
- ✅ Formato PNG de 48x48 píxeles (requisito de Google)
- ✅ Múltiples tamaños: 16x16, 32x32, 48x48, 96x96, 192x192, 512x512
- ✅ Favicon.ico multi-resolución
- ✅ Apple Touch Icon (180x180)
- ✅ Android Chrome icons para PWA

### 2. **Meta Tags SEO Completos** ✅
- Title tag descriptivo y optimizado
- Meta description de 160 caracteres
- Meta keywords relevantes
- Robots meta con directivas completas
- Canonical URL apuntando a revellesabogados.es

### 3. **Open Graph y Twitter Cards** ✅
- Optimización para compartir en redes sociales
- Imágenes y descripciones específicas
- Locale configurado (es_ES)

### 4. **Schema.org JSON-LD** ✅
Datos estructurados para Google:
- LegalService schema
- FAQPage schema (8 preguntas frecuentes)
- LocalBusiness schema
- Información de contacto y ubicación
- Horarios de atención

### 5. **Archivos de SEO Técnico** ✅
- `robots.txt`: Permite indexación completa, referencia al sitemap
- `sitemap.xml`: Sitemap XML con imágenes
- `manifest.json`: Web App Manifest para PWA

### 6. **Performance y Cache** ✅
- Cache-Control headers configurados
- Preconnect para Google Fonts
- Imágenes optimizadas

## Compatibilidad con Hostinger
✅ 100% compatible con Hostinger y cualquier hosting estándar:
- HTML, CSS, JS puros (sin frameworks)
- No requiere Node.js ni build process
- Archivos estáticos listos para subir
- Favicons en formato PNG estándar
- Paths relativos y absolutos correctos

## Instrucciones para Subir a Hostinger

1. **Subir archivos al hosting**:
   ```
   index.html
   styles.css
   script.js
   favicon.ico
   robots.txt
   sitemap.xml
   manifest.json
   /assets/ (carpeta completa)
   ```

2. **Verificar en Google Search Console**:
   - Añadir propiedad revellesabogados.es
   - Enviar sitemap.xml
   - Verificar indexación
   - Comprobar que el favicon se muestra correctamente

3. **Pruebas recomendadas**:
   - [Google Rich Results Test](https://search.google.com/test/rich-results)
   - [Google Mobile-Friendly Test](https://search.google.com/test/mobile-friendly)
   - Verificar favicon en navegadores

## Technology Stack
- **Frontend**: HTML5, CSS3, JavaScript Vanilla
- **SEO**: Schema.org, Open Graph, Twitter Cards
- **Server (dev)**: Python 3 HTTP server
- **Compatibilidad**: Todos los navegadores modernos, responsive

## Recent Changes
- ✅ Optimización completa de SEO siguiendo Google SEO Starter Guide
- ✅ Favicons generados en formato PNG 48x48 (requisito de Google)
- ✅ Todas las URLs actualizadas a revellesabogados.es
- ✅ Robots.txt y sitemap.xml creados
- ✅ Manifest.json para PWA
- ✅ Cache control headers optimizados
- ✅ Compatible con Hostinger y hosting estándar

## Notas Importantes
- El formulario usa Web3Forms API (actualizar access_key en línea 318 de index.html)
- Todo el contenido está en español (es-ES)
- Favicon optimizado según https://staminamarketing.com/blog/solucion-mostrar-favicon-google/
- SEO siguiendo https://developers.google.com/search/docs/fundamentals/seo-starter-guide?hl=es
