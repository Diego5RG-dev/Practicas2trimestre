# 🎮 Damian Dice - Juego de Memoria para Android

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Kotlin](https://img.shields.io/badge/kotlin-2.0.21-purple.svg)
![Android](https://img.shields.io/badge/android-31+-green.svg)

> Un juego de memoria adictivo y desafiante para Android, inspirado en el clásico "Simon Says". ¡Observa la secuencia de colores, repítela correctamente y bate tu récord personal!

## 📋 Tabla de Contenidos

- [Características](#características)
- [Cómo Jugar](#cómo-jugar)
- [Plan de Integración MongoDB](#plan-de-integración-mongodb)
- [Arquitectura Técnica](#arquitectura-técnica)
- [Requisitos del Sistema](#requisitos-del-sistema)
- [Instalación y Ejecución](#instalación-y-ejecución)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Flujo de Trabajo Git](#flujo-de-trabajo-git)

---

## 🎯 Características

- ✨ **Gameplay clásico de memoria** - Secuencias generadas aleatoriamente que aumentan en dificultad
- 🎨 **Interfaz moderna** - Diseño limpio y responsive con Jetpack Compose
- 📊 **Seguimiento de puntuaciones** - Guarda y muestra tu récord histórico
- 🔄 **Persistencia dual** - SQLite (local) + MongoDB (cloud)
- 🔐 **Autenticación Firebase** - Sistema de usuarios integrado
- 📱 **Sincronización en tiempo real** - Datos sincronizados entre dispositivos
- ♿ **Accesibilidad** - Soporte completo para dispositivos accesibles

---

## 🎮 Cómo Jugar

1. **Inicia la partida** - Pulsa el botón de inicio
2. **Observa la secuencia** - Mira cuidadosamente los colores que se iluminan
3. **Repite el patrón** - Toca los colores en el mismo orden
4. **Progresa** - Si aciertas, la secuencia se alarga un paso
5. **¡Perderás si fallas!** - Un solo error y se acaba la partida
6. **Bate tu récord** - Compite contigo mismo para superar puntuaciones anteriores

---

## 📅 Plan de Integración MongoDB

### 🎯 Objetivos

- Implementar persistencia dual (SQLite + MongoDB mediante Realm)
- Integrar autenticación con Firebase
- Sincronización de datos en tiempo real
- Mantener compatibilidad con sistema SQLite existente
- Zero downtime durante la migración

### 📊 Timeline Estimado: 10-14 Días

#### **Fase 1: Preparación (2 días)** - `feature/mongodb-setup`

**Objetivos:**
- Crear rama de feature según gitflow
- Actualizar dependencias de Gradle
- Configurar plugins y sincronizar

**Tareas:**
1. Crear rama: `git checkout -b feature/mongodb-setup develop`
2. Actualizar `gradle/libs.versions.toml`:
   - Realm Kotlin: ✅ Ya presente (v1.15.0)
   - Firebase Auth: ✅ Ya presente (v23.0.0)
   - Firebase BOM: ✅ Ya presente (v33.0.0)
   - Kotlinx Coroutines: ✅ Ya presente (v1.8.0)
3. Actualizar `app/build.gradle.kts`:
   - Agregar plugin Realm Kotlin: ✅ Ya presente
   - Agregar Google Services plugin: ⏳ Pendiente
4. Validar sincronización: `./gradlew assembleDebug`

**Archivos a modificar:**
- `app/build.gradle.kts` - Agregar Google Services plugin
- `build.gradle.kts` (root) - Agregar classpath de Google Services

---

#### **Fase 2: Modelos de Datos (2 días)** - `feature/mongodb-models`

**Objetivos:**
- Definir estructura de objetos Realm
- Crear modelos para GameSession, GameRound, PlayerStatistics
- Implementar serialización JSON

**Estructura de carpetas:**
```
app/src/main/java/jc/dam/damiandice/
├── data/
│   ├── models/
│   │   ├── GameSession.kt        # Sesión de juego completa
│   │   ├── GameRound.kt          # Ronda individual
│   │   ├── PlayerStatistics.kt   # Estadísticas del jugador
│   │   └── SyncMetadata.kt       # Metadata de sincronización
│   └── mappers/
│       ├── GameSessionMapper.kt  # Conversión DTO ↔ Realm
│       └── StatisticsMapper.kt
```

**Modelos Principales:**

```kotlin
// GameSession.kt
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import org.mongodb.kbson.ObjectId

class GameSession : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    var userId: String = ""
    var sessionDate: String = ""  // ISO 8601
    var totalScore: Int = 0
    var totalRounds: Int = 0
    var gameSequence: String = ""  // JSON stringified
    var isLocalOnly: Boolean = false  // Sincronización pendiente
    var deviceId: String = ""
    var appVersion: String = ""
    var syncedAt: String? = null
}

// GameRound.kt
class GameRound : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    var sessionId: ObjectId? = null
    var roundNumber: Int = 0
    var sequenceLength: Int = 0
    var playerMoves: String = ""  // JSON
    var isCorrect: Boolean = false
    var timestamp: String = ""
}

// PlayerStatistics.kt
class PlayerStatistics : RealmObject {
    @PrimaryKey
    var userId: String = ""
    var totalSessionsCompleted: Int = 0
    var bestScore: Int = 0
    var totalRoundsPlayed: Int = 0
    var averageScore: Double = 0.0
    var lastPlayDate: String = ""
    var gamesThisMonth: Int = 0
    var achievements: String = ""  // JSON array
}
```

**Tareas:**
1. Crear carpeta `/data/models/`
2. Implementar modelos Realm con anotaciones correctas
3. Crear mappers para conversión SQLite ↔ Realm
4. Validar serialización JSON de arrays de secuencias

---

#### **Fase 3: Capa Abstracta de Datos (3 días)** - `feature/mongodb-data-layer`

**Objetivos:**
- Implementar interfaces para abstracción de persistencia
- Crear ControllerMongoDB con operaciones CRUD
- Implementar queries con Flow<> para reactividad

**Estructura:**
```
app/src/main/java/jc/dam/damiandice/
├── data/
│   ├── controllers/
│   │   ├── IDataController.kt         # Interface abstracta
│   │   ├── ControllerMongoDB.kt       # Implementación Realm
│   │   ├── ControllerSqlite.kt        # Existente
│   │   └── ControllerDualPersistence.kt  # Orquestador
│   ├── repositories/
│   │   ├── GameRepository.kt
│   │   └── StatisticsRepository.kt
```

**Interface Principal:**
```kotlin
interface IDataController {
    suspend fun saveGameSession(session: GameSession): Result<String>
    suspend fun getHighScore(userId: String): Result<Int>
    suspend fun getSessions(userId: String): Result<List<GameSession>>
    fun observeHighScore(userId: String): Flow<Int>
    suspend fun syncWithCloud(userId: String): Result<Unit>
    suspend fun deleteAllUserData(userId: String): Result<Unit>
}
```

**Implementación ControllerMongoDB:**
```kotlin
class ControllerMongoDB {
    private val realm: Realm = runBlocking { Realm.open() }
    
    suspend fun insertGameSession(session: GameSession): Result<String> {
        return try {
            val sessionId = withContext(Dispatchers.IO) {
                realm.write {
                    val managedSession = copyToRealm(session)
                    managedSession._id.toHexString()
                }
            }
            Result.success(sessionId)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    fun observeHighScore(userId: String): Flow<Int> = flow {
        realm.query<GameSession>("userId == $0", userId)
            .asFlow()
            .collect { results ->
                emit(results.list.maxOfOrNull { it.totalScore } ?: 0)
            }
    }
}
```

**Tareas:**
1. Crear interface `IDataController`
2. Implementar `ControllerMongoDB` completo con:
   - CRUD operations
   - Flow queries reactivas
   - Error handling
   - Logging detallado
3. Validar transacciones Realm
4. Crear tests unitarios

---

#### **Fase 4: Persistencia Dual (3 días)** - `feature/mongodb-dual-persistence`

**Objetivos:**
- Orquestar escrituras simultáneas SQLite + MongoDB
- Implementar fallback automático
- Garantizar consistencia de datos
- Manejar conflictos de sincronización

**ControllerDualPersistence:**
```kotlin
class ControllerDualPersistence(
    private val sqliteDb: ControllerSqlite,
    private val mongoDb: ControllerMongoDB,
    private val logger: Logger
) : IDataController {
    
    override suspend fun saveGameSession(session: GameSession): Result<String> {
        return withContext(Dispatchers.IO) {
            // Escritura dual con fallback
            val sqliteResult = try {
                sqliteDb.insertarPuntuacion(session.totalScore, session.sessionDate)
                Result.success(session._id.toHexString())
            } catch (e: Exception) {
                logger.error("SQLite write failed: ${e.message}")
                Result.failure(e)
            }
            
            val mongoResult = try {
                mongoDb.insertGameSession(session)
            } catch (e: Exception) {
                logger.error("MongoDB write failed: ${e.message}")
                // Marcar como pendiente de sincronización
                session.isLocalOnly = true
                mongoDb.insertGameSession(session)
            }
            
            // Retornar éxito si al menos uno funciona
            sqliteResult.orElse { mongoResult }
        }
    }
    
    override suspend fun syncPendingData(userId: String): Result<Unit> {
        return withContext(Dispatchers.IO) {
            try {
                val pendingSessions = mongoDb.getPendingSessions(userId)
                pendingSessions.forEach { session ->
                    mongoDb.updateSyncStatus(session._id, "synced")
                }
                Result.success(Unit)
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
}
```

**Tareas:**
1. Implementar `ControllerDualPersistence`
2. Diseñar estrategia de fallback
3. Crear sistema de retry automático
4. Implementar detección y resolución de conflictos
5. Agregar logging comprehensivo
6. Tests de integración dual

---

#### **Fase 5: Integración Firebase + ViewModel (2-3 días)** - `feature/mongodb-viewmodel-integration`

**Objetivos:**
- Integrar Firebase Authentication
- Actualizar MyViewModel con MongoDB
- Implementar sincronización en background
- Mantener compatibilidad con UI existente

**Cambios en MyViewModel:**
```kotlin
class MyViewModel(
    private val db: ControllerSqlite,
    private val dualPersistence: ControllerDualPersistence,
    private val firebaseAuth: FirebaseAuth
) : ViewModel() {
    
    private val currentUser = MutableLiveData<FirebaseUser?>()
    private val syncStatus = MutableLiveData<SyncStatus>(SyncStatus.IDLE)
    
    init {
        firebaseAuth.currentUser?.let {
            currentUser.value = it
            observeRemoteData(it.uid)
        }
    }
    
    fun esRecord(posibleRecord: Int) {
        if (posibleRecord > RondasSuperadas.record.value) {
            // Guardar en SQLite (existente)
            db.insertarPuntuacion(posibleRecord, LocalDateTime.now().toString())
            
            // Guardar en MongoDB/Realm
            val session = GameSession().apply {
                score = posibleRecord
                date = LocalDateTime.now().toString()
                userId = currentUser.value?.uid ?: "anonymous"
            }
            
            viewModelScope.launch {
                val result = dualPersistence.saveGameSession(session)
                result.onFailure { error ->
                    Log.e(TAG_LOG, "Error guardando en MongoDB: ${error.message}")
                }
            }
            
            RondasSuperadas.record.value = posibleRecord
            Log.d(TAG_LOG, "Es record")
        }
    }
    
    private fun observeRemoteData(userId: String) {
        dualPersistence.observeHighScore(userId)
            .onEach { remoteScore ->
                // Actualizar si el score remoto es mayor
                if (remoteScore > RondasSuperadas.record.value) {
                    RondasSuperadas.record.value = remoteScore
                }
            }
            .launchIn(viewModelScope)
    }
}
```

**Background Sync con WorkManager:**
```kotlin
class SyncWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        return@withContext try {
            val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return@withContext Result.retry()
            val dualPersistence = // Inyectar instancia
            dualPersistence.syncPendingData(userId)
                .onSuccess { Result.success() }
                .onFailure { Result.retry() }
                .getOrNull() ?: Result.retry()
        } catch (e: Exception) {
            Result.retry()
        }
    }
}

// En MainActivity.kt
fun setupPeriodicSync() {
    val syncWork = PeriodicWorkRequestBuilder<SyncWorker>(
        15, TimeUnit.MINUTES
    ).build()
    
    WorkManager.getInstance(this).enqueueUniquePeriodicWork(
        "mongodb_sync",
        ExistingPeriodicWorkPolicy.KEEP,
        syncWork
    )
}
```

**Tareas:**
1. Configurar Firebase Authentication
2. Integrar en MyViewModel
3. Agregar WorkManager para sincronización periódica
4. Implementar observable para cambios remotos
5. Manejar estados de conexión
6. Tests de integración completos

---

#### **Fase 6: Testing, Seguridad y Rollback (2 días)** - `feature/mongodb-testing-security`

**Objetivos:**
- Cobertura de testing completa
- Configurar Firestore Security Rules
- Implementar estrategia de rollback
- Validación end-to-end

**Testing:**
```kotlin
// ControllerMongoDBTest.kt
class ControllerMongoDBTest {
    @get:Rule
    val instantExecutorRule = InstantTaskExecutorRule()
    
    @Test
    fun `insertGameSession should save successfully`() = runTest {
        val session = GameSession().apply {
            userId = "test-user"
            totalScore = 100
        }
        
        val result = mongoDb.insertGameSession(session)
        
        result.isSuccess
        assertTrue(result.getOrNull()?.isNotEmpty() ?: false)
    }
    
    @Test
    fun `observeHighScore should emit updates`() = runTest {
        val result = mutableListOf<Int>()
        
        mongoDb.observeHighScore("test-user")
            .take(2)
            .collectIndexed { _, value ->
                result.add(value)
            }
        
        assertEquals(2, result.size)
    }
}
```

**Firestore Security Rules:**
```javascript
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    match /gameSessions/{document=**} {
      allow read, write: if request.auth != null 
        && request.auth.uid == resource.data.userId;
    }
    
    match /statistics/{document=**} {
      allow read: if request.auth != null 
        && request.auth.uid == document;
      allow write: if request.auth != null 
        && request.auth.uid == resource.data.userId;
    }
  }
}
```

**Feature Flags:**
```kotlin
enum class PersistenceStrategy {
    SQLITE_ONLY,
    MONGODB_ONLY,
    DUAL
}

object PersistenceConfig {
    val strategy: PersistenceStrategy = when {
        BuildConfig.DEBUG -> PersistenceStrategy.DUAL
        BuildConfig.FLAVOR == "beta" -> PersistenceStrategy.DUAL
        else -> PersistenceStrategy.SQLITE_ONLY
    }
}
```

**Rollback Strategy:**
- Mantener rama `release/1.0` estable
- Si MongoDB falla, volver a `release/1.0` sin MongoDB
- Usar feature flags para desactivar MongoDB sin redeploying
- Mantener logs completos para debugging

**Tareas:**
1. Escribir tests unitarios completos
2. Escribir tests de integración
3. Configurar Firestore Rules
4. Implementar feature flags
5. Documentar rollback procedure
6. Validación end-to-end manual

---

### 🔄 Flujo de Ramas (Gitflow)

```
develop (rama principal de desarrollo)
├── feature/mongodb-setup
│   └── Merge a develop después de completar Fase 1
├── feature/mongodb-models
│   └── Merge a develop después de completar Fase 2
├── feature/mongodb-data-layer
│   └── Merge a develop después de completar Fase 3
├── feature/mongodb-dual-persistence
│   └── Merge a develop después de completar Fase 4
├── feature/mongodb-viewmodel-integration
│   └── Merge a develop después de completar Fase 5
├── feature/mongodb-testing-security
│   └── Merge a develop después de completar Fase 6
└── release/1.1 (versión de producción)
    └── Rama para release final con MongoDB integrado
```

### 📋 Consideraciones de Diseño

| Aspecto | Decisión | Razón |
|--------|----------|-------|
| **Sincronización** | Periódica (15 min) | Menor consumo de batería, suficiente para este caso de uso |
| **Migración histórica** | Lazy (on-demand) | No bloquea startup de app |
| **Versionado schema** | Version field en modelos | Permite evolucionar schema sin breaking changes |
| **Realm Sync** | Manual con Flow | Control total, sin costos adicionales |
| **Feature flags** | PersistenceStrategy enum | Fácil rollback sin recompilación |

---

## 🏗️ Arquitectura Técnica

### Stack Tecnológico

```
┌─────────────────────────────────────────┐
│   Jetpack Compose UI Layer              │
├─────────────────────────────────────────┤
│   MyViewModel (MVVM)                    │
├─────────────────────────────────────────┤
│   Repository Pattern                    │
├─────────────────────────────────────────┤
│   ControllerDualPersistence             │
│   ├── ControllerSqlite ←─ Existente    │
│   └── ControllerMongoDB ←─ Nuevo       │
├─────────────────────────────────────────┤
│   Local DB (SQLite) | Realm/MongoDB     │
├─────────────────────────────────────────┤
│   Firebase Auth | Cloud Firestore       │
└─────────────────────────────────────────┘
```

### Componentes Principales

- **MyViewModel**: Lógica del juego y gestión de estado
- **IDataController**: Interface para abstracción de persistencia
- **ControllerDualPersistence**: Orquestación de escrituras duales
- **ControllerMongoDB**: Operaciones Realm/MongoDB
- **GameRepository**: Abstracción de datos del juego
- **SyncWorker**: Sincronización en background

### Flujo de Datos

```
Usuario Juega
    ↓
MyViewModel.esRecord()
    ↓
ControllerDualPersistence.saveGameSession()
    ├→ ControllerSqlite.insertarPuntuacion() (SQLite)
    └→ ControllerMongoDB.insertGameSession() (Realm)
    ↓
Datos guardados localmente
    ↓
WorkManager: SyncWorker (cada 15 minutos)
    ├→ Sincroniza datos pendientes con MongoDB
    └→ Verifica actualizaciones remotas
    ↓
Flow observables actualizan UI reactivamente
```

---

## 📱 Requisitos del Sistema

### Requisitos de Desarrollo

- **Android Studio**: Flamingo (2023.1.0) o superior
- **JDK**: 11 o superior
- **SDK de Android**: API 31+ (Android 12)
- **Gradle**: 8.13.1 (incluido)

### Requisitos de Runtime

- **API Android mínima**: 31 (Android 12)
- **API Android objetivo**: 36 (Android 15)
- **Memoria**: 512MB mínimo
- **Almacenamiento**: ~50MB para app + datos

### Dependencias Principales

```
androidx.lifecycle:lifecycle-runtime-ktx:2.9.4
androidx.compose:compose-bom:2024.09.00
io.realm.kotlin:library-base:1.15.0
com.google.firebase:firebase-auth-ktx:23.0.0
com.google.firebase:firebase-bom:33.0.0
org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.0
androidx.work:work-runtime-ktx:2.8.1 (para SyncWorker)
```

---

## 🚀 Instalación y Ejecución

### Pasos Iniciales

1. **Clonar repositorio**
   ```bash
   git clone <repo-url>
   cd Practicas2trimestre
   ```

2. **Configurar ramas**
   ```bash
   git checkout develop
   git pull origin develop
   ```

3. **Sincronizar Gradle**
   ```bash
   ./gradlew clean
   ./gradlew assembleDebug
   ```

4. **Configurar Firebase (futuro)**
   - Descargar `google-services.json` desde Firebase Console
   - Colocar en `app/`
   - Reemplazar valores en `strings.xml`

5. **Ejecutar en emulador**
   ```bash
   ./gradlew installDebug
   ```

### Verificación de Instalación

- La app debe abrirse en el emulador sin errores
- El juego debe funcionar correctamente
- Los récords deben guardarse en SQLite
- Logs sin excepciones en Logcat

---

## 📂 Estructura del Proyecto

```
Practicas2trimestre/
├── gradle/
│   └── libs.versions.toml           # Versiones centralizadas de dependencias
├── app/
│   ├── build.gradle.kts             # Configuración Gradle de app
│   ├── proguard-rules.pro           # Reglas ProGuard
│   └── src/main/java/jc/dam/damiandice/
│       ├── MainActivity.kt          # Activity principal
│       ├── MyViewModel.kt           # Lógica del juego
│       ├── UI.kt                    # Composables de UI
│       ├── Datos.kt                 # Modelos de datos (juego)
│       ├── Estados.kt               # Enum de estados
│       ├── RondasSuperadas.kt       # Gestión de récords
│       ├── ControllerSqlite.kt      # Persistencia SQLite (existente)
│       ├── ControllerPreference.kt  # SharedPreferences
│       ├── InterfazControlador.kt   # Interface de controladores
│       ├── data/
│       │   ├── models/              # ⭐ Nuevas clases Realm
│       │   ├── controllers/         # ⭐ ControllerMongoDB, Dual, etc
│       │   ├── repositories/        # ⭐ Repository pattern
│       │   └── mappers/             # ⭐ Conversión de datos
│       └── ui/
│           └── theme/               # Temas de Compose
├── build.gradle.kts                 # Configuración root
├── settings.gradle.kts              # Configuración de módulos
├── README.md                        # Este archivo
├── plan/
│   ├── HOJA_DE_RUTA.md             # Roadmap del proyecto
│   ├── CONFIGURACION_MONGODB_FIREBASE.md
│   ├── caracteristica-mongodb-integration-1.md
│   └── RESUMEN_EJECUTIVO.md
└── gradlew / gradlew.bat            # Gradle wrapper
```

---

## 🔄 Flujo de Trabajo Git

### Creación de Feature Branch

```bash
# Actualizar develop
git checkout develop
git pull origin develop

# Crear feature branch
git checkout -b feature/mongodb-setup

# Trabajar en la feature
git add .
git commit -m "feat: [mongodb] Setup initial dependencies"
git push origin feature/mongodb-setup

# Crear Pull Request en GitHub
# → Solicitar review
# → Merge a develop cuando esté aprobado
```

### Convención de Commits

```
feat: Nueva funcionalidad
fix: Corrección de bug
refactor: Refactorización de código
test: Agregar/modificar tests
docs: Cambios de documentación
chore: Cambios en herramientas/config

Ejemplo: 
feat(mongodb): Implementar ControllerMongoDB con CRUD operations
fix(sync): Resolver conflicto de sincronización en GameSession
```

### Versionado (SemVer)

```
1.0.0 → Versión actual (solo SQLite)
1.1.0 → MongoDB integration (MINOR bump)
1.1.1 → Bug fix (PATCH bump)
2.0.0 → Breaking changes (MAJOR bump)
```

---

## 📊 Matriz de Responsabilidades - RACI

| Tarea | Dev | QA | Lead | Cliente |
|------|-----|----|----|---------|
| Código MongoDB | A | I | R | C |
| Code Review | R | I | A | - |
| Testing | A | R | I | - |
| Deploy | R | - | A | C |
| Documentation | R | - | A | C |

**A = Accountable (Responsable) | R = Responsible (Ejecutor) | C = Consulted (Consultado) | I = Informed (Informado)**

---

## ✅ Criterios de Aceptación

- ✓ Todas las tareas de las 6 fases completadas
- ✓ Cobertura de testing ≥ 80%
- ✓ Cero regresiones en funcionalidad SQLite
- ✓ Sincronización de datos funcionando correctamente
- ✓ App estable en emuladores API 31+
- ✓ Documentación completa
- ✓ Rollback plan documentado y testeado

---

## 🤝 Contribuir

Las contribuciones deben:
1. Seguir el flujo de trabajo Gitflow
2. Incluir tests para nuevas funcionalidades
3. Pasar linting y code review
4. Actualizar documentación relevante

---

## 📝 Licencia

[Especificar licencia]

---

## 📧 Contacto

Para preguntas o sugerencias sobre el proyecto:
- Abrir issue en GitHub
- Contactar al equipo de desarrollo

---

**Última actualización**: 19 de Enero, 2026  
**Versión del documento**: 2.0 (Plan MongoDB Completo)
