# SIGIA personal – versión simplificada
1. Haz una copia de seguridad de tu Google Sheets existente. Conserva las hojas originales.
2. En Apps Script sustituye Code.gs por el nuevo archivo. Guarda. Ejecuta instalar (conserva la clave existente). Implementar > Gestionar implementaciones > editar > nueva versión > implementar. Conserva la URL y clave.
3. En GitHub sustituye index.html, style.css y app.js. No publiques claves. Espera la publicación de Pages y recarga.
4. Conecta con la URL y clave anteriores. Configura categorías, estantes, cajas y productos. Imprime etiquetas al final. Busca por código o nombre.
5. Los códigos existentes no cambian. Las cantidades se calculan desde la hoja Kardex anterior, que permanece oculta en la interfaz (no eliminarla). Al editar un producto distribuido en varias cajas, se solicita confirmación para consolidarlo en una sola. Eliminar productos retira su saldo y conserva el historial. No se pueden eliminar cajas con stock ni categorías/ubicaciones en uso.
6. Cámara: requiere HTTPS, permiso y BarcodeDetector compatible; si no está disponible usa lector USB o búsqueda manual. Etiquetas: usa escala 100% y prueba con tu lector. El código usa JsBarcode desde CDN.
7. Prueba con copia de datos antes de reemplazar la versión anterior. No se ha probado contra tu cuenta Google. El acceso sigue siendo por clave de administrador, no publicar la clave.
