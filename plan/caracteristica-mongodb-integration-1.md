---
objetivo: Integración de MongoDB en Damian Dice - Migración de SQLite a MongoDB con sincronización en la nube
version: 1.0
fecha_creacion: 2026-01-14
ultima_actualizacion: 2026-01-14
propietario: Equipo de Desarrollo
estado: 'Planeado'
etiquetas: ['caracteristica', 'migracion', 'persistencia', 'base-datos']
---

# Introducción

![Estado: Planeado](https://img.shields.io/badge/estado-Planeado-blue)

Este plan de implementación detalla la integración de MongoDB en la aplicación Damian Dice, migrando el sistema actual de persistencia de datos basado en SQLite/SharedPreferences a una solución basada en MongoDB con Realm SDK. El objetivo es mejorar la escalabilidad, permitir sincronización en la nube y proporcionar una mejor experiencia de usuario con datos sincronizados entre dispositivos.

## 1. Requisitos y Restricciones

### Requisitos Funcionales

- **REQ-001**: Almacenar puntuaciones de partidas en MongoDB con metadata (fecha, duración, rondas)
- **REQ-002**: Mantener un historial completo de partidas jugadas
- **REQ-003**: Sincronizar datos entre dispositivos del mismo usuario
- **REQ-004**: Permitir consultas y estadísticas (mejor puntuación, promedio, tendencias)
- **REQ-005**: Mantener compatibilidad hacia atrás con datos SQLite existentes
- **REQ-006**: Implementar autenticación de usuario (anónima inicialmente)

### Requisitos No Funcionales

- **RNF-001**: Sincronización debe funcionar con conectividad intermitente (offline-first)
- **RNF-002**: Latencia máxima de escritura en BD local: <100ms
- **RNF-003**: Sincronización a cloud debe completarse en <5 segundos
- **RNF-004**: Soporte para API mínimo 31 (Android 12)

### Restricciones Técnicas

- **CON-001**: Usar Kotlin como lenguaje principal
- **CON-002**: Mantener arquitectura MVVM existente
- **CON-003**: Integración con Jetpack Compose sin cambios mayores en UI
- **CON-004**: Compatibilidad con gradle build system actual
- **CON-005**: Versión de Java mínima: 11

### Restricciones de Proceso

- **CON-006**: Usar gitflow: rama `feature/mongodb-integration` desde `develop`
- **CON-007**: Commits significativos en español
- **CON-008**: Cambios versionados según SemVer (incrementar a 1.1.0)

### Directrices de Seguridad

- **SEC-001**: Usar Firebase Authentication para identidad de usuario
- **SEC-002**: Encriptar datos en tránsito (HTTPS/TLS)
- **SEC-003**: Validar permisos de acceso en MongoDB Atlas con reglas de seguridad
- **SEC-004**: No almacenar tokens en SharedPreferences sin encripción

### Patrones a Seguir

- **PAT-001**: Implementar patrón Repository para acceso a datos
- **PAT-002**: Usar inyección de dependencias para testabilidad
- **PAT-003**: Crear interfaz `InterfazControlador` que ambos controladores implementen
- **PAT-004**: Usar corrutinas de Kotlin para operaciones asíncronas

## 2. Pasos de Implementación

### Fase 1: Preparación y Configuración de Dependencias ✨

**OBJETIVO-001**: Preparar el entorno de desarrollo con todas las dependencias necesarias para MongoDB/Realm

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-001 | Crear rama `feature/mongodb-integration` desde `develop` | | |
| TAREA-002 | Agregar dependencias de Realm (io.realm.kotlin) en `/gradle/libs.versions.toml` | | |
| TAREA-003 | Agregar dependencia de Firebase Authentication en `/gradle/libs.versions.toml` | | |
| TAREA-004 | Actualizar `app/build.gradle.kts` con plugins de Realm | | |
| TAREA-005 | Sincronizar Gradle y validar que no haya conflictos de dependencias | | |
| TAREA-006 | Crear archivo de configuración `realm-config.properties` con credenciales de MongoDB Atlas | | |

**Detalles Técnicos:**
- Versión recomendada Realm: 1.15.0 o superior
- Versión Firebase: 33.0.0 o superior
- Agregar plugin Realm en `plugins { }` de `app/build.gradle.kts`
- Dependencias exactas en libs.versions.toml:

```toml
[libraries]
realm-kotlin-library = "io.realm.kotlin:library-base:1.15.0"
firebase-auth = "com.google.firebase:firebase-auth-ktx:23.0.0"
firebase-bom = "com.google.firebase:firebase-bom:33.0.0"
kotlinx-coroutines = "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.0"

[plugins]
realm-kotlin = { id = "io.realm.kotlin", version = "1.15.0" }
```

---

### Fase 2: Diseño de Modelos de Datos MongoDB 🗄️

**OBJETIVO-002**: Crear los modelos de datos que representen las entidades en MongoDB

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-007 | Crear archivo `GameSession.kt` con modelo de sesión de juego | | |
| TAREA-008 | Crear archivo `GameRound.kt` con modelo de ronda individual | | |
| TAREA-009 | Crear archivo `PlayerStatistics.kt` con estadísticas del jugador | | |
| TAREA-010 | Documentar esquema de datos con ejemplos JSON | | |
| TAREA-011 | Implementar anotaciones de Realm (PrimaryKey, Index) en modelos | | |

**Detalles Técnicos:**

Ubicación: `/app/src/main/java/jc/dam/damiandice/data/models/`

**Archivo: GameSession.kt**
```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import kotlinx.serialization.SerialName
import org.mongodb.kbson.ObjectId
import java.time.LocalDateTime

class GameSession : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    var userId: String = ""  // Firebase UID
    var score: Int = 0  // Puntuación final
    var roundsCompleted: Int = 0  // Rondas superadas
    var duration: Long = 0  // Duración en milisegundos
    var startedAt: Long = System.currentTimeMillis()
    var endedAt: Long? = null
    var gameStatus: String = "ONGOING"  // ONGOING, COMPLETED, FAILED
    var sequence: String = ""  // Secuencia JSON-encoded
    var cloudSyncedAt: Long? = null  // Timestamp de sincronización
    var isLocal: Boolean = true  // Flag para sincronización
}

class GameRound : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    var sessionId: String = ""  // Referencia a GameSession
    var roundNumber: Int = 0
    var sequenceLength: Int = 0
    var playerSequenceCorrect: Boolean = false
    var completedAt: Long = System.currentTimeMillis()
}

class PlayerStatistics : RealmObject {
    @PrimaryKey
    var userId: String = ""  // Firebase UID
    
    var totalGamesPlayed: Int = 0
    var totalRoundsCompleted: Int = 0
    var bestScore: Int = 0
    var averageScore: Double = 0.0
    var totalPlayTime: Long = 0
    var lastGameAt: Long? = null
    var createdAt: Long = System.currentTimeMillis()
    var updatedAt: Long = System.currentTimeMillis()
}
```

---

### Fase 3: Implementación del Controlador MongoDB 🔧

**OBJETIVO-003**: Crear el controlador MongoDB que implemente las operaciones CRUD y sincronización

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-012 | Crear interfaz `IDataController` abstrayendo operaciones CRUD | | |
| TAREA-013 | Implementar `ControllerMongoDB.kt` que implemente `IDataController` | | |
| TAREA-014 | Implementar operación: `insertGameSession()` | | |
| TAREA-015 | Implementar operación: `getHighScore()` asíncrona con Flow | | |
| TAREA-016 | Implementar operación: `getAllGameSessions()` con paginación | | |
| TAREA-017 | Implementar operación: `updatePlayerStatistics()` | | |
| TAREA-018 | Implementar sincronización automática al conectarse a red | | |
| TAREA-019 | Agregar manejo de errores y reintentos con exponential backoff | | |

**Detalles Técnicos:**

Ubicación: `/app/src/main/java/jc/dam/damiandice/data/controllers/`

**Archivo: IDataController.kt**
```kotlin
package jc.dam.damiandice.data.controllers

import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.flow.Flow

interface IDataController {
    suspend fun insertGameSession(session: GameSession): Boolean
    suspend fun getHighScore(userId: String): Int
    suspend fun getAllGameSessions(userId: String): Flow<List<GameSession>>
    suspend fun updatePlayerStatistics(stats: PlayerStatistics): Boolean
    suspend fun syncToCloud(): Boolean
}
```

**Archivo: ControllerMongoDB.kt**
```kotlin
package jc.dam.damiandice.data.controllers

import android.content.Context
import com.google.firebase.auth.FirebaseAuth
import io.realm.kotlin.Realm
import io.realm.kotlin.ext.query
import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

class ControllerMongoDB(context: Context) : IDataController {
    
    private val realm: Realm = Realm.open()
    private val auth = FirebaseAuth.getInstance()
    
    override suspend fun insertGameSession(session: GameSession): Boolean {
        return try {
            session.userId = auth.currentUser?.uid ?: return false
            realm.write {
                copyToRealm(session)
            }
            true
        } catch (e: Exception) {
            e.printStackTrace()
            false
        }
    }
    
    override suspend fun getHighScore(userId: String): Int {
        return try {
            realm.query<GameSession>("userId == $0", userId)
                .find()
                .maxOfOrNull { it.score } ?: 0
        } catch (e: Exception) {
            e.printStackTrace()
            0
        }
    }
    
    override suspend fun getAllGameSessions(userId: String): Flow<List<GameSession>> {
        return realm.query<GameSession>("userId == $0 SORT(endedAt DESC)", userId)
            .find()
            .asFlow()
            .map { results ->
                results.list.toList()
            }
    }
    
    override suspend fun updatePlayerStatistics(stats: PlayerStatistics): Boolean {
        return try {
            realm.write {
                stats.updatedAt = System.currentTimeMillis()
                copyToRealm(stats)
            }
            true
        } catch (e: Exception) {
            e.printStackTrace()
            false
        }
    }
    
    override suspend fun syncToCloud(): Boolean {
        // Implementación de sincronización con MongoDB Atlas
        // Se realizará en fase 4
        return true
    }
    
    fun close() {
        realm.close()
    }
}
```

---

### Fase 4: Integración con ViewModel y Migración 🔄

**OBJETIVO-004**: Integrar el nuevo controlador MongoDB en la arquitectura MVVM y migrar datos

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-020 | Refactorizar `MyViewModel.kt` para inyectar `ControllerMongoDB` | | |
| TAREA-021 | Crear `DataMigrationHelper.kt` para migrar datos SQLite → MongoDB | | |
| TAREA-022 | Implementar `migrateLegacyData()` que se ejecute en primer arranque | | |
| TAREA-023 | Actualizar `MainActivity.kt` para inicializar Firebase Auth | | |
| TAREA-024 | Cambiar todas las llamadas de `ControllerSqlite` a `ControllerMongoDB` | | |
| TAREA-025 | Crear `SharedPreferencesManager.kt` para encriptar tokens de autenticación | | |
| TAREA-026 | Implementar sincronización automática al guardar puntuaciones | | |

**Detalles Técnicos:**

Modificaciones en `/app/src/main/java/jc/dam/damiandice/MyViewModel.kt`:
- Inyectar `ControllerMongoDB` en constructor
- Cambiar `victorias` de `Int` a `StateFlow<Int>` que se actualice desde MongoDB
- Agregar método `saveGameSession()` que persista en MongoDB
- Agregar método `syncData()` para sincronización manual

Archivo: `DataMigrationHelper.kt`
```kotlin
package jc.dam.damiandice.data.migration

import jc.dam.damiandice.ControllerSqlite
import jc.dam.damiandice.data.controllers.ControllerMongoDB
import jc.dam.damiandice.data.models.GameSession

object DataMigrationHelper {
    suspend fun migrateSQLiteToMongoDB(
        sqliteController: ControllerSqlite,
        mongoController: ControllerMongoDB,
        userId: String
    ): Boolean {
        return try {
            val highScore = sqliteController.obtenerRecord()
            
            // Crear sesión de juego con datos históricos
            val session = GameSession().apply {
                this.userId = userId
                this.score = highScore
                this.roundsCompleted = highScore
                this.gameStatus = "COMPLETED"
            }
            
            mongoController.insertGameSession(session)
            true
        } catch (e: Exception) {
            e.printStackTrace()
            false
        }
    }
}
```

---

## 3. Alternativas

- **ALT-001**: Usar Firebase Firestore en lugar de MongoDB Realm - más simple pero menos control. No elegido porque Realm ofrece mejor sincronización offline-first.
- **ALT-002**: Mantener SQLite + agregar sincronización REST personalizada - más complejo de mantener. No elegido para simplificar.
- **ALT-003**: Usar Room (arquitectura de Android) + MongoDB sincronización - Mix de tecnologías. Descartado por complejidad.

## 4. Dependencias

- **DEP-001**: Firebase Authentication SDK para gestión de usuarios
- **DEP-002**: MongoDB Realm SDK para Android para persistencia local y sincronización
- **DEP-003**: Kotlin Coroutines para operaciones asíncronas
- **DEP-004**: Firebase Cloud Messaging (futuro, para notificaciones de sincronización)
- **DEP-005**: MongoDB Atlas cuenta configurada con colecciones y reglas de seguridad

## 5. Archivos Afectados y Nuevos

### Archivos que se Modificarán

| Archivo | Cambios |
|---------|---------|
| `app/build.gradle.kts` | Agregar plugins y dependencias de Realm, Firebase |
| `gradle/libs.versions.toml` | Versiones de nuevas librerías |
| `app/src/main/java/jc/dam/damiandice/MyViewModel.kt` | Inyectar ControllerMongoDB, refactorizar estado |
| `app/src/main/java/jc/dam/damiandice/MainActivity.kt` | Inicializar Firebase, ejecutar migración |
| `AndroidManifest.xml` | Agregar permisos: INTERNET, CHANGE_NETWORK_STATE |

### Archivos Nuevos a Crear

| Archivo | Propósito |
|---------|----------|
| `data/models/GameSession.kt` | Modelo de sesión de juego |
| `data/models/GameRound.kt` | Modelo de ronda individual |
| `data/models/PlayerStatistics.kt` | Estadísticas del jugador |
| `data/controllers/IDataController.kt` | Interfaz de controlador |
| `data/controllers/ControllerMongoDB.kt` | Implementación MongoDB |
| `data/migration/DataMigrationHelper.kt` | Herramienta de migración |
| `util/SharedPreferencesManager.kt` | Gestión segura de preferencias |
| `util/NetworkListener.kt` | Listener de conectividad para sincronización |

## 6. Pruebas

### Pruebas Unitarias

- **PRUEBA-001**: `ControllerMongoDBTest.kt` - Validar CRUD operations (inserción, lectura, actualización)
- **PRUEBA-002**: `DataMigrationHelperTest.kt` - Validar migración de SQLite a MongoDB
- **PRUEBA-003**: `PlayerStatisticsTest.kt` - Validar cálculos de estadísticas

### Pruebas de Integración

- **PRUEBA-004**: `GameSessionIntegrationTest.kt` - Flujo completo: crear sesión, guardar en MongoDB, sincronizar
- **PRUEBA-005**: `SyncIntegrationTest.kt` - Validar sincronización offline-first y recuperación en línea

### Pruebas Funcionales

- **PRUEBA-006**: Jugar una partida completa y verificar que se guarde en MongoDB
- **PRUEBA-007**: Desconectar red, jugar, reconectar y verificar sincronización
- **PRUEBA-008**: Acceder desde otro dispositivo y verificar datos sincronizados

### Pruebas de Rendimiento

- **PRUEBA-009**: Latencia de inserción <100ms (10 inserciones)
- **PRUEBA-010**: Sincronización a cloud <5 segundos (50 partidas)

## 7. Riesgos y Supuestos

### Riesgos

- **RIESGO-001**: Pérdida de datos durante migración SQLite → MongoDB
  - *Mitigación*: Implementar script de validación post-migración
  
- **RIESGO-002**: Problemas de sincronización con conectividad intermitente
  - *Mitigación*: Implementar reintentos con exponential backoff y caché local
  
- **RIESGO-003**: Aumento en tamaño de APK por nuevas dependencias
  - *Mitigación*: Usar Proguard/R8 obfuscation (ya configurado)
  
- **RIESGO-004**: Compatibilidad con dispositivos Android <31
  - *Mitigación*: Validar minSdk en build.gradle.kts

### Supuestos

- **SUPUESTO-001**: Usuario optará por autenticación anónima inicialmente
- **SUPUESTO-002**: Conexión a internet disponible para sincronización (pero con soporte offline)
- **SUPUESTO-003**: MongoDB Atlas estará configurado y disponible
- **SUPUESTO-004**: Firebase project ya está creado y configurado

## 8. Commits Significativos

Commits que se generarán siguiendo convenciones de gitflow:

```
1. feat(mongodb): agregar dependencias de Realm y Firebase
   - Actualizar gradle/libs.versions.toml con versiones
   - Configurar plugins de Realm en app/build.gradle.kts
   - Referencia: TAREA-002, TAREA-003, TAREA-004

2. feat(models): crear modelos de datos para MongoDB
   - Implementar GameSession, GameRound, PlayerStatistics
   - Agregar anotaciones de Realm (PrimaryKey, Index)
   - Referencia: TAREA-007, TAREA-008, TAREA-009

3. feat(data): implementar ControllerMongoDB con operaciones CRUD
   - Crear interfaz IDataController
   - Implementar operaciones: insert, getHighScore, getAllSessions
   - Referencia: TAREA-012, TAREA-013, TAREA-014

4. feat(migration): implementar migración de SQLite a MongoDB
   - Crear DataMigrationHelper con validación
   - Refactorizar MyViewModel para usar ControllerMongoDB
   - Referencia: TAREA-021, TAREA-020

5. feat(sync): agregar sincronización automática con MongoDB Atlas
   - Implementar NetworkListener para detectar cambios de conectividad
   - Agregar sincronización automática en segundo plano
   - Referencia: TAREA-018, TAREA-026

6. chore(version): actualizar versión a 1.1.0 en build.gradle.kts
   - Versión SemVer: 1.0.0 → 1.1.0
   - Actualizar versionCode en defaultConfig
```

## 9. Documentación

### Documentación Técnica a Crear

1. **MONGODB-SCHEMA.md** - Esquema de colecciones en MongoDB Atlas
   - Colecciones: `gameSessions`, `playerStatistics`, `gameRounds`
   - Índices recomendados
   - Ejemplos de documentos

2. **SETUP-MONGODB.md** - Guía de configuración
   - Crear cuenta MongoDB Atlas
   - Configurar APP ID y claves de API
   - Configurar reglas de seguridad

3. **MIGRATION-GUIDE.md** - Guía de migración para usuarios
   - Pasos para actualizar de v1.0 a v1.1
   - Compatibilidad hacia atrás
   - Troubleshooting

4. **API-DOCUMENTATION.md** - Documentación de métodos
   - ControllerMongoDB API
   - Flujos de sincronización
   - Manejo de errores

### Diagramas a Incluir

```
Arquitectura de Persistencia (antes → después):

ANTES:
┌─────────────┐
│ ViewModel   │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│ ControllerSqlite    │
└──────┬──────────────┘
       │
       ▼
   ┌───────┐      ┌──────────────────┐
   │SQLite │      │SharedPreferences │
   └───────┘      └──────────────────┘

DESPUÉS:
┌─────────────┐
│ ViewModel   │
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ ControllerMongoDB    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────┐      ┌─────────────────────┐
│Realm (Local DB)  │ ◄──► │MongoDB Atlas (Cloud)│
└──────────────────┘      └─────────────────────┘
       │
       ▼
    Firebase Auth
```

## 10. Lecturas Adicionales / Especificaciones Relacionadas

- [MongoDB Realm Documentation](https://www.mongodb.com/docs/realm/sdk/kotlin/)
- [Firebase Authentication for Android](https://firebase.google.com/docs/auth)
- [Android MVVM Architecture Best Practices](https://developer.android.com/topic/architecture)
- [Kotlin Coroutines Guide](https://kotlinlang.org/docs/coroutines-overview.html)
- [MongoDB Atlas Setup Guide](https://www.mongodb.com/docs/atlas/getting-started/)
- [Gitflow Workflow Documentation](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- [Android SharedPreferences Encryption](https://developer.android.com/topic/security/data)

