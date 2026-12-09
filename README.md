# Rally de la Independencia AR (`dolores_rally`)

Juego de búsqueda en **Realidad Aumentada** por **Dolores Hidalgo**, construido con **Flutter** y desarrollo guiado por pruebas (**TDD**).

> Desarrollo Móvil Integral · UTNG  
> Prof. Anastacio Rodríguez García

## Características principales

- **Geodesia directa e inversa (`lib/dominio/geo.dart`)**: distancia Haversine, rumbo inicial, diferencia angular circular, filtro pasa-bajas circular y función `destino()` probada ida y vuelta en 9 direcciones.
- **Azar reproducible e inyectado (`lib/dominio/aparicion.dart`)**: muestreo uniforme por área en anillo con raíz cuadrada (`Random` inyectado con semilla en pruebas y separación mínima opcional).
- **Radar circular y "Frío o Caliente" (`lib/dominio/radar.dart` + `lib/presentacion/radar_widget.dart`)**: conversión de coordenadas polares a cartesianas pintadas con `CustomPainter` y umbrales monotónicos de temperatura.
- **Reglas de juego con `sealed class` (`lib/dominio/partida.dart`)**: `ResultadoCaptura` (`Capturado`, `Fallo`, `SeEscapo`), 100 puntos al primer intento / 50 al segundo, huida y reubicación tras 2 fallos.
- **Persistencia desacoplada (`AlmacenColeccion`)**: `AlmacenPrefs` (`shared_preferences`) para juego real guardando únicamente IDs y puntaje (nunca coordenadas) y `AlmacenMemoria` para modo demo y pruebas.
- **Modo Demo para salón de clases**: deslizador de brújula y botones para caminar (`-10 m`, `+10 m`, `+2 m`).

## Cómo ejecutar

```powershell
cd dolores_rally
flutter pub get
flutter test
flutter analyze
flutter run
```
