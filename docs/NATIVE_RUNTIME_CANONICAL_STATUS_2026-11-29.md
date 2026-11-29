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
