MI HOGAR FINANZAS - PWA

USO RAPIDO
1. Descomprime la carpeta.
2. Para probarla en PC, ejecuta dentro de la carpeta:
   python3 -m http.server 8080
3. Abre http://localhost:8080
4. En Android/Chrome usa "Instalar aplicación" o "Agregar a pantalla principal".

IMPORTANTE
- Los datos se guardan en localStorage del navegador.
- Descarga respaldos JSON con frecuencia.
- Las tasas iniciales son manuales. En Ajustes puedes colocar un endpoint HTTPS propio que devuelva:
  {"bcv": 1.0, "binance": 1.0}
- Chart.js se carga desde jsDelivr y el Service Worker intenta almacenarlo para uso posterior sin conexión.
- Para instalarla como PWA en un teléfono debe publicarse bajo HTTPS (por ejemplo, Vercel, Netlify o GitHub Pages).
