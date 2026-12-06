# Jean Streaming - Tu Portal de Streaming Premium

Una plataforma moderna, rápida y responsiva para la venta de cuentas de servicios de streaming y productos digitales. Desarrollada como una Single Page Application (SPA) con React, sin necesidad de backend.

---

## 🛠️ Tecnologías Utilizadas

<div align="center">
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
    <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
    <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" />
</div>

**Características Técnicas:**
- **React 18 vía Babel CDN:** SPA sin proceso de build, lista para servir desde cualquier servidor estático.
- **Tailwind CSS:** Diseño responsivo con clases utilitarias y soporte Dark/Light Mode.
- **JSON configurables:** El catálogo de servicios y la configuración de la tienda se gestionan desde archivos `.json` externos.
- **Google Fonts:** Tipografía *Outfit* para una interfaz moderna y premium.

---

## 🌟 Características

- **Slider Cinemático:** Carrusel de estrenos con transiciones suaves y progresión automática.
- **Dark / Light Mode:** Alternancia de tema en tiempo real sin recarga de página.
- **Catálogo Dinámico:** Tarjetas de servicios cargadas desde `tienda_config.json` con soporte de badges (Oferta, Sin Stock, etc.).
- **Gestión de Stock:** Servicios agotados se muestran visualmente deshabilitados con opción de consultar disponibilidad.
- **Pasarela de Pago con QR:** Modal a pantalla completa con códigos QR para Yape, Plin y Prexpe almacenados localmente.
- **Integración con WhatsApp:** Generación automática de mensajes pre-llenados con el plan y servicio seleccionado.
- **Totalmente Responsivo:** Optimizado para móviles, tablets y escritorio.

---

## 📁 Estructura del Proyecto

```
Streaming_Pro/
├── index.html              # SPA principal con React + lógica de la tienda
├── tienda_config.json      # Configuración: servicios, precios, pagos y redes sociales
├── peliculas.json          # Catálogo del slider de estrenos
├── img/
│   ├── JP.ico              # Favicon e ícono del sitio
│   ├── qr_yape.jpeg        # QR de pago Yape
│   ├── qr_plin.jpeg        # QR de pago Plin
│   └── qr_prexpe.jpeg      # QR de pago Prexpe
└── README.md               # Documentación del proyecto
```

---

## ⚙️ Configuración

Para editar los servicios de la tienda, modifica `tienda_config.json`:

```json
{
  "services": [
    {
      "id": "netflix",
      "name": "Netflix",
      "color": "#E50914",
      "plan": "Plan Premium 4K",
      "price": "16.00",
      "features": ["Calidad 4K HDR", "Perfiles estables con PIN"],
      "status": "Disponible",
      "badge": ""
    }
  ]
}
```

Para agregar contenido al slider, modifica `peliculas.json`:

```json
[
  {
    "id": "tmdb-1",
    "title": "Nombre del Estreno",
    "platform": "Netflix",
    "backdropUrl": "https://url-de-tu-imagen.jpg"
  }
]
```

---

## 🚀 Uso

1. **Clonar** el repositorio:
   ```bash
   git clone https://github.com/GV-JeanPool/Jean-Streaming.git
   ```
2. Copiar la carpeta dentro de `htdocs` de XAMPP.
3. Iniciar Apache desde el Panel de Control de XAMPP.
4. Abrir en el navegador: `http://localhost/Jean-Streaming/`

> ⚠️ No abrir `index.html` directamente con doble clic. Usar siempre un servidor local (XAMPP) para que los archivos `.json` carguen correctamente.

---

## ✉️ Contacto

- **GV Jean Pool** 🐱
