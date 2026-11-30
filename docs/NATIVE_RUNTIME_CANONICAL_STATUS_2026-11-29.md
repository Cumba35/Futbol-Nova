# Fútbol Nova — estado del runtime canónico y sincronización

**Fecha:** 29 de noviembre de 2026  
**Repositorio de runtime oficial:** [Nova-Nexus-C35/Futbol-Nova](https://github.com/Nova-Nexus-C35/Futbol-Nova)  
**Rama:** `work/futbol-nova-completion-audit-2026-11-27`  
**PR:** [#5 — Completar auditoría y validación de Fútbol Nova nativo](https://github.com/Nova-Nexus-C35/Futbol-Nova/pull/5)

## Separación de repositorios

- `Cumba35/Futbol-Nova` conserva la versión histórica Godot 4.4.1 y su historial.
- `Nova-Nexus-C35/Futbol-Nova` contiene el runtime canónico Android nativo: Java 17, C++17 y OpenGL ES 3.0.
- No se copian escenas Godot al motor nativo ni se importan archivos C++ aislados a este repositorio antiguo. La sincronización de código debe hacerse desde el repositorio canónico y solo después de validar la migración completa.
- No se modifica `main` directamente; esta nota se propone mediante PR borrador.

## Mejora visual registrada — 29-11-2026

El motor nativo ahora dispone de una política C++ de poses por jugador:

- Locomoción con balanceo de piernas y brazos.
- Pase y tiro con extensión diferenciada de pierna, elevación y compensación del tronco.
- Regate con toques alternos.
- Estirada de portero con apertura de brazos y caída lateral.
- Celebración con elevación de brazos.
- La pose de tackle está definida y cubierta por prueba, pero la lógica real de entradas todavía no dispara ese estado.

Archivos canónicos:
- `native-android/app/src/main/cpp/PlayerAnimationPolicy.h`
- `native-android/app/src/main/cpp/native_engine.cpp`
- `tools/test_player_animation_policy.cpp`
- `.github/workflows/futbol-nova-native-android.yml`

La prueba C++ host se compiló localmente en el entorno de desarrollo y terminó correctamente. La nueva ejecución GitHub Actions del runtime nativo se encuentra pendiente; no se declara la APK validada por esta modificación.

## Trabajo visual pendiente

- Cargador GLB completo y buffers de malla.
- Modelo humano esquelético con skinning.
- Clips deportivos originales o con licencia compatible (idle, carrera, pase, tiro, regate, entrada, salto/cabezazo, caída y recuperación).
- Retargeting, materiales/texturas y optimización GPU.
- Prueba de partido y rendimiento en teléfono Android ARM64.

El parser cgltf 1.15 ya está integrado como frontera de inspección, pero todavía no carga una malla skinned al renderer. No presentar el modelo procedural como equivalente a un jugador FIFA/PES final.

## Regla de licencias

Solo se reutilizarán código y assets con licencia comprobada en el commit y en cada recurso individual. Mantener avisos/atribución y evitar dependencias que comprometan Android ARM64, el funcionamiento offline o la licencia del producto.


## Avance sincronizado — importación GLB y skinning GLES (29-11-2026)

El runtime canónico Nova-Nexus-C35/Futbol-Nova, rama `work/futbol-nova-completion-audit-2026-11-27`, commit de referencia `dce6aff841a28e2ae1c657424bdbb2a92792187d` y siguientes iteraciones, ha ampliado el pipeline glTF:

- Extracción de mallas trianguladas, índices, POSITION/NORMAL/UV, JOINTS_0/WEIGHTS_0, huesos e inverse-bind.
- Muestreo de canales translation/rotation/scale con STEP, LINEAR y CUBICSPLINE.
- Cálculo jerárquico de matrices de skin y deformación de vértices por CPU.
- Shader GLES 3.0 con UBO para hasta 64 huesos, VAO/VBO/EBO y selección de clips por estado.
- JNI recibe el modelo opcional desde Java en `app/src/main/assets/players/nova_humanoid.glb`; si no existe o falla, se conserva el futbolista procedural.

**Límite importante:** no se ha incluido todavía un modelo humano GLB real en assets. Por tanto, la APK continúa mostrando los actores procedurales hasta que se añada un recurso concreto y licenciado. El shader actual aplica color sólido de equipación; materiales PBR/texturas, normales, varios skins y soporte de mallas externas/morph targets siguen pendientes.

La ejecución CI que probó la primera revisión del cargador detectó y permitió corregir la ausencia accidental de `inspectGltfMemory`; la nueva ejecución debe completar todas las pruebas C++ y el build Android antes de dar por estable esta iteración. No hay validación física en teléfono todavía.


## Estado CI más reciente — 29-11-2026

- Run #350 detectó y permitió corregir la pérdida de `inspectGltfMemory` durante la ampliación del parser.
- Run #364: pruebas C++ host, incluida la carga de una fixture con malla esquelética, pasaron; la integración estática detectó una comprobación textual del fallback que se corrigió en el README del asset.
- Run #372: nueva ejecución de la rama canónica, con shaders GLES y corrección del fallback, estaba pendiente al momento de actualizar esta nota.
- Esta rama Cumba35 contiene solo la documentación espejo; no tiene el código nativo completo ni una APK propia. La compilación oficial se realiza en Nova-Nexus-C35/Futbol-Nova.


## Corrección de empaquetado Android — 29-11-2026

La compilación run #372 encontró un duplicado de nombre en el merge de assets: `players/README.md` chocaba con el archivo existente `data/players/README.md`. Se conservó íntegro el texto de la guía y se renombró a `players/NOVA_HUMANOID_MODEL_GUIDE.md`; el test estático apunta ahora a esa ruta. El runtime canónico amplió además el UBO a 128 huesos.

Run #378 incluye la fixture GLB binaria y pasó las pruebas C++ host; aún no había terminado el build Android cuando se registró esta nota. La rama Cumba35 continúa siendo espejo documental del repositorio canónico.


## Modelo humano candidato — 29-11-2026

Se identificó [Footballer de Vinish.dev](https://vinish.dev/free-3d-models/athletes), un GLB de 705 KB, 13,880 triángulos, 1.80 m, rig de 17 huesos y clips Idle/Walk/Run bajo CC BY 4.0. Requiere atribución: `"Footballer" by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0`. Es la primera opción para probar el importador con un futbolista real, pero el archivo binario aún no se ha añadido al repositorio; se debe inspeccionar antes de empaquetarlo.


## CI y atribución glTF — 29-11-2026

Run #399 (`46297054985`) terminó **success**: pruebas host C++, integración estática, Java unit tests, APK Android ARM64, verificación de la biblioteca nativa y subida del artefacto. Después se añadió captura de `asset.copyright` y `asset.generator` del glTF para conservar la atribución de cada modelo. Run #406 (`46297278655`) ya pasó las pruebas host y estaba construyendo la APK.


### Atribución preparada para el modelo candidato

La guía canónica registra el modelo Footballer de Vinish.dev (17 huesos, 1.80 m, Idle/Walk/Run), CC BY 4.0. Crédito obligatorio: `"Footballer" by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0`. El binario no está todavía en assets y no se afirma que los jugadores humanos estén activos.


## APK ARM64 verificada — 29-11-2026

Run #406 (`46297278655`) del repositorio canónico terminó **success** en todas las etapas. Artefacto `futbol-nova-native-android-arm64`, ID `15324637448`; APK `app-debug.apk`, 4,332,681 bytes; SHA-256 `516350fdfb34b77d9c62355df48f8dad750d6dbf7909b6aaf58eefe2c1cb51a3`. Se verificó `lib/arm64-v8a/libfutbolnova.so` y la integridad del APK. La APK aún usa jugadores procedurales porque el modelo humano GLB no se ha incorporado.


## Sincronización de avances — 30-11-2026

El runtime Android nativo de Nova-Nexus-C35/Futbol-Nova (rama `work/futbol-nova-completion-audit-2026-11-27`) incorporó:

- Modelo humano GLB real `players/nova_humanoid.glb`, tomado de `kendrekaran/striker-3d` commit `57847f87ff3d924712a1bb37df9dae391aedc315`. El README y el archivo `assets/LICENSE-quaternius.txt` del origen identifican Quaternius "Animated Men", CC0 1.0. Se copió solo el binario, no el código del juego externo.
- GLB con 31 articulaciones, 9 materiales y 11 clips. El renderer aplica la paleta de equipo a camiseta, panel, pantalón y medias; conserva los colores base de piel, cabello, ojos y calzado. PBR/texturas pendientes.
- Prueba host ampliada para cargar el GLB real mediante el parser de producción y verificar skin, geometría, materiales y clips Idle/Walk/Run.
- Fuera de juego evaluado en el momento del pase; se señala al receptor marcado cuando toca/interviene en el balón, y se cancela si otro jugador interviene primero.
- Tiro libre indirecto con regla de segundo toque: gol directo = saque de meta; gol en propia puerta = córner.
- Fallback de animación seguro a Idle/Walk/Run cuando el GLB no incluye clips específicos de fútbol.

**CI de esta revisión:** todavía pendiente al momento de esta sincronización. El último APK verificado (run #412) no contiene el nuevo GLB; no debe distribuirse como la versión actualizada. Sigue pendiente compilar la revisión, instalarla y jugar un amistoso completo en un teléfono Android ARM64.

Este repositorio Cumba35 conserva el árbol Godot histórico y solo refleja el estado mediante documentación; el código Android nativo se mantiene en Nova-Nexus-C35 para no mezclar arquitecturas.


## APK con modelo humano verificada — 30-11-2026

La revisión canónica de Nova-Nexus-C35/Futbol-Nova, commit `436a88ce38bb5772857c6007fae3c052430a5148`, terminó **success** en GitHub Actions run #470 (`46329130609`).

- Pasaron todas las pruebas C++ (incluido parser del GLB real y fuera de juego), validación de datos, integración estática, JUnit, build Android debug, verificación de APK y biblioteca ARM64.
- Artefacto: ID `15337226965`, 3,816,386 bytes, expira 2026-12-14.
- APK: 4,543,360 bytes; SHA-256 `92db8a948e9560987949d0ab9871fd1a10166f2a9ea4cbb517aa638042275b44`.
- Contiene `assets/players/nova_humanoid.glb` (498,212 bytes) y `lib/arm64-v8a/libfutbolnova.so` (941,936 bytes).

**Pendiente:** instalarla y jugar un amistoso completo en teléfono ARM64. Este build no certifica todavía rendimiento/estabilidad en dispositivo ni finalización de todas las reglas y animaciones avanzadas. Esta rama Cumba35 sigue siendo espejo documental; el código Android nativo canónico permanece en Nova-Nexus-C35.


## Revalidación del HEAD documental — run #472
- Run #472 (`46329332834`) del repositorio canónico: **success** en HEAD `8e69f51ff06e15039726fb91fb335203c540cbcb`.
- Pasaron nuevamente todas las pruebas C++, parser GLB real, fuera de juego, validación de datos, integración estática, JUnit, build Android, verificación ARM64 y publicación.
- Artefacto ID `15337487629`, 3,816,381 bytes; expira 2026-12-14.
- APK: 4,543,360 bytes; SHA-256 `551d52aaeff1b3e23431b6b39089a32f5f18c6c01a71aaa5cf3d250e3cb1c61b`.
- Incluye el GLB humano CC0 y `lib/arm64-v8a/libfutbolnova.so`.
