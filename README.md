<p align="center"><img src="desktop/build/icon.png" width="96" alt=""></p>

# Entrenador A1/A3

Entrenador sin conexión para el examen de drones A1/A3 de AESA. Practicas por materias con la explicación de cada respuesta, repasas tus fallos y haces simulacros con el formato del examen.

*Offline trainer, in Spanish, for the Spanish A1/A3 drone theory exam (EU open category).*

![Pantalla de inicio: nueve drones, uno por materia, a la altura de las preguntas dominadas](docs/captura.png)

> **No es una app oficial ni usa preguntas de AESA.** Las preguntas son originales, escritas a partir del temario y del reglamento, y pueden tener errores. Si algo no cuadra, manda el texto legal.

## Descargar

En [Releases](https://github.com/Dabelu/EntrenadorA1A3/releases/latest):

- **Cualquier sistema:** `EntrenadorA1A3.html`. Ábrelo con el navegador; no necesita conexión ni instalación.
- **Windows:** `EntrenadorA1A3-Windows.zip`. Descomprime y abre el `.exe`, no se instala. No está firmado: si SmartScreen avisa, «Más información» y «Ejecutar de todas formas».
- **Mac:** `EntrenadorA1A3-Mac.dmg`, para Apple Silicon e Intel con macOS 13 o posterior. Ábrelo y arrastra la app a Aplicaciones. No está certificada por Apple, así que macOS la bloquea la primera vez: intenta abrirla, ve a Ajustes del Sistema > Privacidad y seguridad y pulsa «Abrir igualmente».
- **Linux:** el `.AppImage`. Dale permiso de ejecución y ábrelo.

El progreso se guarda en tu navegador o en tu equipo. No se envía a ningún sitio.

## Qué incluye

- **231 preguntas en 9 materias**, con explicación y referencia. De ellas, 9 cambian de datos cada vez.
- **Simulacros:** 40 preguntas en 40 minutos, o 20 en 20 para la revalidación. Se aprueba con el 75 %.
- **Repaso de fallos:** una pregunta fallada vuelve hasta que la aciertas dos veces seguidas.
- **Teclado:** `A`-`D` o `1`-`4` para responder, flechas para moverte.

## Sin confirmar

- AESA no publica cómo reparte las preguntas entre materias. Aquí se reparten casi por igual.
- El temario de AESA menciona un registro de drones del Ministerio del Interior. El Tribunal Supremo anuló esa parte del RD 517/2024, así que no hay preguntas sobre él.
- El temario y el reglamento cambian. Las preguntas siguen la edición 12 del temario y el Reglamento (UE) 2019/947 consolidado a 1 de mayo de 2025.

## Fuentes

- [AESA, formación en categoría abierta](https://www.seguridadaerea.gob.es/es/ambitos/drones/formacion-de-pilotos-a-distancia-de-uas-drones/formacion-de-pilotos-uas-drones-en-categoria-rabiertar)
- [AESA, temario A1/A3 (ed. 12)](https://www.seguridadaerea.gob.es/sites/default/files/_Formacion.temario.completo.Ed12.pdf)
- [Reglamento (UE) 2019/947](https://eur-lex.europa.eu/legal-content/ES/TXT/?uri=CELEX:02019R0947-20250501)
- [Real Decreto 517/2024](https://www.boe.es/buscar/act.php?id=BOE-A-2024-11377)

## Otros exámenes

- [Entrenador A2](https://github.com/Dabelu/EntrenadorA2)
- [Entrenador Radiofonista](https://github.com/Dabelu/EntrenadorRadiofonista)
- [Entrenador STS](https://github.com/Dabelu/EntrenadorSTS)

## Corregir o añadir preguntas

Están en `src/bank1.js` (materias 1 a 4) y `src/bank2.js` (5 a 9), una por línea. Las que cambian de datos están en `src/app.js`. No cambies el `id` de una pregunta existente: el progreso guardado depende de él.

```sh
npm install
npm test                    # genera EntrenadorA1A3.html y lo prueba (necesita Chrome)
cd desktop && npm install
npm run dist                # programas de Windows y Linux en dist-desktop/
npm run dist:mac            # DMG de Mac, solo desde un Mac
```

## Licencia

Código y preguntas: © 2026 Dabelu, [todos los derechos reservados](LICENSE). Puedes descargar la app y usarla gratis para uso personal. Tipografía B612: [SIL Open Font License 1.1](fonts/OFL.txt).
