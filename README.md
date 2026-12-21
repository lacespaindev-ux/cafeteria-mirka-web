# Cafetería Mirka · demo de Lace

Web estática minimalista. Desde la raíz: `python3 -m http.server 8000 --directory dist`. La URL del QR debe terminar en `/#carta`.

Datos tomados de fuentes públicas (pendientes de confirmar con Mirka antes de producción):
- Carta y precios: https://carta.menu/restaurants/gijon/mirka/menu
- Dirección, teléfono (664 69 33 78) y horario: https://www.foodyas.com/ES/Gij%C3%B3n/101405285686582/Cafeter%C3%ADa-Mirka

Pensada para móvil: menú arriba a la derecha, carta deslizable por categorías y loader de entrada (se salta con #carta). Incluye "abierto ahora" (hora de Madrid), Instagram @cafeteriamirka y reservas y encargos (recoger en tienda o envío a casa) que abren WhatsApp (wa.me/34664693378) con el mensaje preparado; el número sale de fuentes públicas y hay que confirmar que es el WhatsApp de Mirka.

Pendiente: horario del domingo, precios de café y dulces, WhatsApp oficial y fotos reales. La imagen del tiramisú está generada con IA y recortada (PNG/WebP con transparencia).

## Datos a confirmar con Mirka
- Precios con fuente: carta.menu (platos, bebidas) y una reseña de Tripadvisor (café con leche y rosquilla, 1,70 €).
- Precios estimados (sin fuente pública): café 1,30 €, rosquilla 1,00 €, tiramisú 3,50 €, tarta de tres chocolates 3,50 €.
- Teléfono: hay dos números públicos, 664 69 33 78 (Foodyas, carta.menu; es el que usa WhatsApp en la web) y 984 49 80 92 (fijo en fichas tipo Sluurpy). Se cambia en `dist/index.html` (const WA y los enlaces tel:).
- Facebook: enlace de Foodyas (facebook.com/101405285686582), sin verificar.
- Mapa: iframe de Google Maps sin clave API.
