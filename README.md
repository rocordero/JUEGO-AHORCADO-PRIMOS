# Ahorcado - Teoremas de Cordero

Juego web interactivo de Ahorcado basado en los Teoremas de Cordero, con evaluación de enteros $k$, pistas de letras al obtener números primos en $F_1(k)$ o $F_2(k)$, banco de 100 palabras (de 6 o más letras) y pase de acceso temporal de **2 días (48 horas)** por **$4.00 USD** mediante PayPal.

## Reglas del juego
- **Palabra oculta:** Se selecciona al azar una palabra de 6 o más letras de la lista interna.
- **Evaluación de $k$:** Tienes hasta **10 usos de $k$** por ronda. Si al menos uno de los valores $F_1(k)$ o $F_2(k)$ es primo, se desbloquea una letra de pista de la palabra; si ninguno es primo, se agrega una pieza al dibujo del ahorcado.
- **Letras y dibujo:** Adivinar una letra revela sus casillas; fallar suma una pieza hasta completar las **6 piezas**.

## Configuración de PayPal
1. Obtén tu **Client ID** en el portal de desarrolladores de PayPal (*Apps & Credentials*, en **Sandbox** para pruebas o **Live** para cobros reales).
2. En `index.html`, reemplaza `TU_PAYPAL_CLIENT_ID` por tu Client ID real manteniendo `&currency=USD`.
3. No incluyas la llave secreta (*Secret*) dentro de `index.html` ni en un repositorio público.

## Publicación en GitHub Pages
1. Sube `index.html` (y opcionalmente `README.md`, `.nojekyll` y `.gitignore`) a la rama principal de tu repositorio.
