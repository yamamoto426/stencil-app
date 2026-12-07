# 🎨 Creador de Stencil — Yamamoto Labs

Aplicación web progresiva (PWA) que transforma fotografías, dibujos y logotipos en **plantillas de corte (stencils) listas para imprimir y recortar**. Genera automáticamente **puentes de sujeción** para evitar que las piezas internas ("islas") se desprendan al cortar el material.

🔗 **Demo en vivo:** [yamamoto426.github.io/stencil-app](https://yamamoto426.github.io/stencil-app/)

---

## ✨ Características principales

* **Procesamiento 100% local:** Todas las imágenes se procesan directamente en el navegador del usuario; ningún archivo se sube a servidores externos, garantizando privacidad total y máxima velocidad.
* **Soporte multicapa (1 a 8 colores):** Crea desde stencils clásicos monocromáticos hasta plantillas separadas por capas de color para proyectos complejos.
* **Tres motores de detección:**
  * **Global:** Ideal para siluetas, dibujos vectoriales y logotipos de alto contraste.
  * **Adaptativo:** Optimizado para fotografías con sombras y degradados.
  * **Contorno:** Extrae únicamente las líneas principales.
* **Ajustes finos en tiempo real:**
  * Control de umbral de corte (zonas claras/oscuras).
  * Suavizado de bordes para simplificar trazos difíciles de cortar.
  * Eliminación automática de ruido o manchas pequeñas.
  * Ajuste del grosor de los puentes y marco exterior.
  * Opción de inversión (cortar zonas claras en lugar de oscuras).
* **Exportación versátil:** Descarga directa en PNG, paquete ZIP con todas las capas separadas o envío directo a impresión.
* **Instalable (PWA):** Funciona como aplicación nativa en Android, iOS y escritorio.

---

## 🚀 Cómo usar la aplicación

1. **Sube una imagen:** Arrastra un archivo, selecciónalo desde tu galería o usa la cámara directamente.
2. **Configura las capas:** Elige entre 1 y 8 colores según el nivel de detalle que necesites.
3. **Ajusta los parámetros:** Selecciona el método de procesamiento y regula el grosor de los puentes o el suavizado hasta obtener un corte limpio.
4. **Exporta:** Descarga el archivo PNG, el ZIP por capas o imprime directamente.

---

## 🛠️ Tecnologías utilizadas

* **HTML5 / CSS3** (Diseño responsivo y soporte PWA)
* **JavaScript (Vanilla)** & **HTML5 Canvas API** (Procesamiento de píxeles y generación de puentes en tiempo real)
* **JSZip** (Empaquetado de múltiples capas en formato `.zip`)
* **GitHub Pages** (Despliegue y alojamiento)

---

## 📄 Licencia y autoría

Desarrollado por **Yamamoto Labs**. Todos los derechos reservados.
