# Garmin connector

Read this reference only if the host has a Garmin connector and you will use it for the request. Treat these names as a guide: verify which operations the connector exposes and use the equivalent if the names differ.

| To find… | Operation |
|---|---|
| Weekly volume (km, time, elevation gain) | `garmin_search_activities` with `groupBy: week` |
| Which workouts the athlete did | `garmin_search_activities` → `activityId` |
| Workout details (splits, load, training effect) | `garmin_get_activity` |
| Recorded laps, time in zones, heart-rate drift | `garmin_get_activity_fit` |
| Whether they completed a structured workout and its steps | `garmin_get_activity_workouts` |
| Recovery | `garmin_get_hrv_history` (trend and baseline range), `garmin_get_sleep_history`, `garmin_get_heart_rate` (resting) |
| Heart-rate zones and lactate threshold | `garmin_get_heart_rate_zones` |
| Preferred training days | `garmin_get_profile_settings` |

The read-only connector described here does not expose training readiness, training status, acute or chronic load, or race predictions. Base your assessment on the data the connector returns, even if the app displays additional metrics.
