# Conector Garmin

Lee esta referencia solo si el entorno tiene un conector Garmin y lo vas a usar en la consulta. Estos nombres son orientativos: comprueba qué operaciones expone el conector y usa el equivalente si los nombres cambian.

| Para saber… | Operación |
|---|---|
| Volumen por semana (km, tiempo, D+) | `garmin_search_activities` con `groupBy: week` |
| Qué sesiones hizo | `garmin_search_activities` → `activityId` |
| Detalle de una sesión (parciales, carga, efecto de entrenamiento) | `garmin_get_activity` |
| Vueltas reales, tiempo en zonas, deriva cardiaca | `garmin_get_activity_fit` |
| Si ejecutó un entreno estructurado y sus pasos | `garmin_get_activity_workouts` |
| Recuperación | `garmin_get_hrv_history` (tendencia y rango base), `garmin_get_sleep_history`, `garmin_get_heart_rate` (reposo) |
| Zonas de FC y umbral de lactato | `garmin_get_heart_rate_zones` |
| Días de entreno preferidos | `garmin_get_profile_settings` |

El conector de solo lectura descrito aquí no expone la predisposición para entrenar (*training readiness*), el estado de entrenamiento, la carga aguda/crónica ni las predicciones de carrera. Basa la valoración en los datos que devuelva el conector, aunque la app muestre métricas adicionales.
