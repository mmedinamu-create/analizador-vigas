# Ondas de Rossby · deducción interactiva

Página interactiva que recorre la deducción de la ecuación de las ondas de Rossby, desde Navier–Stokes en un sistema rotatorio hasta la relación de dispersión en el plano β.

Incluye:

1. Plataforma giratoria: trayectoria inercial frente a la vista rotatoria (Coriolis).
2. Parámetro de Coriolis y aproximación del plano β según la latitud.
3. Análisis de escalas (Rossby, Ekman, 1/2ΩT) con fenómenos reales.
4. Teorema de Taylor–Proudman: columnas de fluido.
5. Conservación de la vorticidad absoluta y mecanismo de propagación hacia el oeste.
6. Simulador pseudoespectral (FFT + RK4) de la ecuación de vorticidad barotrópica en el plano β, lineal y no lineal.
7. Relación de dispersión, velocidad de fase y velocidad de grupo con un paquete de ondas.

Todo es HTML y JavaScript sin dependencias externas en tiempo de ejecución (KaTeX y fuentes incluidas en `vendor/`), así que funciona sin conexión: basta abrir `index.html`.

Controles de presentación: botón «Modo presentación» y teclas ← → / PageUp PageDown.

Miguel · Ingeniería Civil · Universidad Nacional de Colombia, Sede Medellín · Grupo PAE
