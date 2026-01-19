# 📋 Plan Detallado: Integración MongoDB en Damian Dice

**Versión**: 2.0  
**Fecha**: 19 de Enero, 2026  
**Duración estimada**: 10-14 días  
**Responsable**: Equipo de Desarrollo

---

## 🎯 Visión General

Implementar un sistema de persistencia dual que mantenga SQLite como fuente local confiable mientras se integra MongoDB mediante Realm como capa de sincronización cloud. La arquitectura permitirá:

- **Compatibilidad**: Cero breaking changes en UI/UX actual
- **Resiliencia**: Fallback automático a SQLite si MongoDB falla
- **Escalabilidad**: Preparación para autenticación multi-usuario y análisis
- **Seguridad**: Cumplimiento de normas de protección de datos

---

## 📊 Desglose de Fases

### **FASE 1: Preparación e Infraestructura (2 días)**

#### Objetivo
Preparar el entorno Gradle, plugins y configuración inicial sin cambios funcionales.

#### 1.1 Crear Rama Feature
```bash
git checkout develop
git pull origin develop
git checkout -b feature/mongodb-setup
```

#### 1.2 Verificación de Dependencias
**Status actual** (ya están presentes):
- ✅ Realm Kotlin: v1.15.0
- ✅ Firebase Auth: v23.0.0
- ✅ Firebase BOM: v33.0.0
- ✅ Kotlinx Coroutines: v1.8.0

**A agregar en `build.gradle.kts` (root)**:
```kotlin
// Agregar en buildscript.dependencies
classpath("com.google.gms:google-services:4.4.0")
```

**A agregar en `app/build.gradle.kts`**:
```kotlin
// Agregar en plugins
id("com.google.gms.google-services")

// Agregar en dependencies
implementation(libs.androidx.work.runtime.ktx)  // Para SyncWorker
```

#### 1.3 Validación
```bash
./gradlew clean
./gradlew assembleDebug --stacktrace
# Debe completarse sin errores
```

#### 1.4 Tareas Específicas
- [ ] Actualizar `app/build.gradle.kts` con Google Services
- [ ] Sincronizar Gradle con IDE
- [ ] Ejecutar `assembleDebug` exitosamente
- [ ] Verificar sin warnings de compatibilidad

---

### **FASE 2: Modelos de Datos Realm (2 días)**

#### Objetivo
Definir estructura de objetos Realm que almacenarán datos de juego.

#### 2.1 Crear Carpeta de Modelos
```bash
mkdir -p app/src/main/java/jc/dam/damiandice/data/models
mkdir -p app/src/main/java/jc/dam/damiandice/data/mappers
```

#### 2.2 Implementar GameSession.kt
```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import org.mongodb.kbson.ObjectId
import java.time.Instant

class GameSession : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    // Identificación
    var userId: String = ""
    var deviceId: String = ""
    
    // Datos de juego
    var sessionDate: String = Instant.now().toString()  // ISO 8601
    var totalScore: Int = 0
    var totalRounds: Int = 0
    var gameSequence: String = ""  // JSON: [0, 2, 1, 3, ...]
    var playerSequence: String = ""  // JSON: [0, 2, 1, ...]
    
    // Metadatos
    var appVersion: String = ""
    var schemaVersion: Int = 1
    var isLocalOnly: Boolean = false  // True si no está sincronizado
    
    // Sincronización
    var syncedAt: String? = null
    var syncRetries: Int = 0
    var lastSyncError: String? = null
    
    // Auditoría
    var createdAt: String = Instant.now().toString()
    var updatedAt: String = Instant.now().toString()
}
```

#### 2.3 Implementar GameRound.kt
```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import org.mongodb.kbson.ObjectId

class GameRound : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    var sessionId: ObjectId? = null
    var roundNumber: Int = 0
    var sequenceLength: Int = 0
    
    // Movimientos del jugador: JSON array [0, 2, 1, 3, ...]
    var playerMoves: String = ""
    var isCorrect: Boolean = false
    
    var timestamp: String = ""
    var durationMs: Long = 0
}
```

#### 2.4 Implementar PlayerStatistics.kt
```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey

class PlayerStatistics : RealmObject {
    @PrimaryKey
    var userId: String = ""
    
    var totalSessionsCompleted: Int = 0
    var bestScore: Int = 0
    var totalRoundsPlayed: Int = 0
    var averageScore: Double = 0.0
    
    var lastPlayDate: String = ""
    var gamesThisMonth: Int = 0
    var gamesThisWeek: Int = 0
    
    // JSON array de achievements
    var achievements: String = ""
    
    // Timestamps
    var createdAt: String = ""
    var updatedAt: String = ""
}
```

#### 2.5 Mappers para Conversión
```kotlin
package jc.dam.damiandice.data.mappers

import jc.dam.damiandice.Datos
import jc.dam.damiandice.data.models.GameSession
import java.time.LocalDateTime
import java.time.format.DateTimeFormatter
import kotlinx.serialization.encodeToString
import kotlinx.serialization.json.Json

object GameSessionMapper {
    private val json = Json { ignoreUnknownKeys = true }
    
    fun fromGameData(
        userId: String,
        score: Int,
        deviceId: String,
        appVersion: String
    ): GameSession = GameSession().apply {
        this.userId = userId
        this.totalScore = score
        this.deviceId = deviceId
        this.appVersion = appVersion
        this.gameSequence = json.encodeToString(Datos.secuenciaMaquina)
        this.sessionDate = LocalDateTime.now()
            .format(DateTimeFormatter.ISO_DATE_TIME)
    }
}
```

#### 2.6 Tareas Específicas
- [ ] Crear carpeta `data/models/`
- [ ] Implementar `GameSession.kt`
- [ ] Implementar `GameRound.kt`
- [ ] Implementar `PlayerStatistics.kt`
- [ ] Crear carpeta `data/mappers/`
- [ ] Implementar `GameSessionMapper.kt`
- [ ] Validar compilación sin errores
- [ ] Commit: `feat(data): Add Realm models for MongoDB integration`

---

### **FASE 3: Capa de Datos Abstracta (3 días)**

#### Objetivo
Implementar interfaces y controladores para persistencia flexible.

#### 3.1 Crear Interface IDataController
```kotlin
package jc.dam.damiandice.data.controllers

import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.flow.Flow

interface IDataController {
    
    // Escritura
    suspend fun saveGameSession(session: GameSession): Result<String>
    suspend fun updatePlayerStats(stats: PlayerStatistics): Result<Unit>
    
    // Lectura
    suspend fun getHighScore(userId: String): Result<Int>
    suspend fun getSessions(userId: String, limit: Int = 10): Result<List<GameSession>>
    suspend fun getPlayerStats(userId: String): Result<PlayerStatistics?>
    
    // Observables (Flow)
    fun observeHighScore(userId: String): Flow<Int>
    fun observeSessions(userId: String): Flow<List<GameSession>>
    
    // Sincronización
    suspend fun syncWithCloud(userId: String): Result<Unit>
    suspend fun getPendingSync(): Result<List<GameSession>>
    
    // Limpieza
    suspend fun deleteAllUserData(userId: String): Result<Unit>
    suspend fun deleteLocalCache(): Result<Unit>
}
```

#### 3.2 Implementar ControllerMongoDB
```kotlin
package jc.dam.damiandice.data.controllers

import android.util.Log
import io.realm.kotlin.Realm
import io.realm.kotlin.ext.query
import io.realm.kotlin.mongodb.sync.SyncConfiguration
import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow
import kotlinx.coroutines.withContext
import java.time.Instant

class ControllerMongoDB : IDataController {
    
    private val TAG = "ControllerMongoDB"
    private lateinit var realm: Realm
    
    suspend fun initialize() {
        withContext(Dispatchers.IO) {
            try {
                realm = Realm.open()
                Log.d(TAG, "Realm initialized successfully")
            } catch (e: Exception) {
                Log.e(TAG, "Error initializing Realm", e)
                throw e
            }
        }
    }
    
    override suspend fun saveGameSession(session: GameSession): Result<String> {
        return withContext(Dispatchers.IO) {
            try {
                val sessionId = realm.write {
                    session.updatedAt = Instant.now().toString()
                    val managed = copyToRealm(session)
                    managed._id.toHexString()
                }
                Log.d(TAG, "Session saved: $sessionId")
                Result.success(sessionId)
            } catch (e: Exception) {
                Log.e(TAG, "Error saving session", e)
                Result.failure(e)
            }
        }
    }
    
    override fun observeHighScore(userId: String): Flow<Int> = flow {
        try {
            realm.query<GameSession>("userId == $0", userId)
                .asFlow()
                .collect { results ->
                    val maxScore = results.list.maxOfOrNull { it.totalScore } ?: 0
                    emit(maxScore)
                }
        } catch (e: Exception) {
            Log.e(TAG, "Error observing high score", e)
            emit(0)
        }
    }
    
    override suspend fun getHighScore(userId: String): Result<Int> {
        return withContext(Dispatchers.IO) {
            try {
                val maxScore = realm.query<GameSession>("userId == $0", userId)
                    .find()
                    .maxOfOrNull { it.totalScore } ?: 0
                Result.success(maxScore)
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
    
    override suspend fun getSessions(userId: String, limit: Int): Result<List<GameSession>> {
        return withContext(Dispatchers.IO) {
            try {
                val sessions = realm.query<GameSession>("userId == $0", userId)
                    .sort("sessionDate")
                    .find()
                    .take(limit)
                Result.success(sessions)
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
    
    override suspend fun deleteAllUserData(userId: String): Result<Unit> {
        return withContext(Dispatchers.IO) {
            try {
                realm.write {
                    val sessionsToDelete = query<GameSession>("userId == $0", userId).find()
                    delete(sessionsToDelete)
                }
                Result.success(Unit)
            } catch (e: Exception) {
                Result.failure(e)
            }
        }
    }
    
    // ... implementar resto de métodos de interface
    
    fun close() {
        realm.close()
    }
}
```

#### 3.3 Tareas Específicas
- [ ] Crear `data/controllers/`
- [ ] Implementar `IDataController.kt`
- [ ] Implementar `ControllerMongoDB.kt` (completo)
- [ ] Crear tests unitarios en `ControllerMongoDBTest.kt`
- [ ] Validar queries y transacciones Realm
- [ ] Commit: `feat(data): Implement MongoDB controller with CRUD operations`

---

### **FASE 4: Persistencia Dual (3 días)**

#### Objetivo
Orquestar escrituras simultáneas en SQLite y MongoDB con fallback automático.

#### 4.1 Implementar ControllerDualPersistence
```kotlin
package jc.dam.damiandice.data.controllers

import android.util.Log
import jc.dam.damiandice.ControllerSqlite
import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import java.time.LocalDateTime

class ControllerDualPersistence(
    private val sqlite: ControllerSqlite,
    private val mongodb: ControllerMongoDB
) : IDataController {
    
    private val TAG = "DualPersistence"
    
    override suspend fun saveGameSession(session: GameSession): Result<String> {
        return withContext(Dispatchers.IO) {
            var sqliteSuccess = false
            var mongoSuccess = false
            var mongoError: Throwable? = null
            
            // Intento 1: Guardar en SQLite (nunca falla)
            try {
                sqlite.insertarPuntuacion(
                    session.totalScore,
                    session.sessionDate
                )
                sqliteSuccess = true
                Log.d(TAG, "SQLite write successful")
            } catch (e: Exception) {
                Log.e(TAG, "SQLite write failed (CRITICAL)", e)
            }
            
            // Intento 2: Guardar en MongoDB (con fallback)
            try {
                val result = mongodb.saveGameSession(session)
                mongoSuccess = result.isSuccess
                if (!mongoSuccess) {
                    mongoError = result.exceptionOrNull()
                    // Marcar como pendiente de sincronización
                    session.isLocalOnly = true
                    mongodb.saveGameSession(session)
                }
                Log.d(TAG, "MongoDB write successful")
            } catch (e: Exception) {
                Log.e(TAG, "MongoDB write failed: ${e.message}")
                mongoError = e
                // Marcar como pendiente
                session.isLocalOnly = true
            }
            
            // Decisión final
            return@withContext when {
                sqliteSuccess && mongoSuccess -> {
                    Result.success(session._id.toHexString())
                }
                sqliteSuccess -> {
                    // SQLite OK, MongoDB falló - será sincronizado después
                    Log.w(TAG, "SQLite OK but MongoDB failed - will retry on sync")
                    Result.success(session._id.toHexString())
                }
                else -> {
                    // Ambos fallaron
                    Result.failure(mongoError ?: Exception("Both storages failed"))
                }
            }
        }
    }
    
    override suspend fun syncPendingData(userId: String): Result<Unit> {
        return withContext(Dispatchers.IO) {
            try {
                // Obtener sesiones pendientes
                val pendingSessions = mongodb.getPendingSync()
                    .getOrNull() ?: emptyList()
                
                Log.d(TAG, "Found ${pendingSessions.size} pending sessions")
                
                // Sincronizar cada una
                pendingSessions.forEach { session ->
                    try {
                        mongodb.saveGameSession(session)
                        session.isLocalOnly = false
                        session.syncedAt = LocalDateTime.now().toString()
                    } catch (e: Exception) {
                        session.syncRetries++
                        Log.e(TAG, "Retry ${session.syncRetries}: ${e.message}")
                    }
                }
                
                Result.success(Unit)
            } catch (e: Exception) {
                Log.e(TAG, "Sync error", e)
                Result.failure(e)
            }
        }
    }
    
    // ... implementar resto de interface
}
```

#### 4.2 Estrategia de Retry
```kotlin
object SyncStrategy {
    const val MAX_RETRIES = 3
    const val INITIAL_DELAY_MS = 1000L  // 1 segundo
    const val MAX_DELAY_MS = 30000L     // 30 segundos
    
    suspend fun executeWithRetry(
        maxRetries: Int = MAX_RETRIES,
        block: suspend () -> Result<Unit>
    ): Result<Unit> {
        var delay = INITIAL_DELAY_MS
        
        repeat(maxRetries) { attempt ->
            val result = block()
            if (result.isSuccess) return result
            
            if (attempt < maxRetries - 1) {
                delay(delay)
                delay = (delay * 1.5).toLong().coerceAtMost(MAX_DELAY_MS)
            }
        }
        
        return Result.failure(Exception("Max retries exceeded"))
    }
}
```

#### 4.3 Tareas Específicas
- [ ] Implementar `ControllerDualPersistence.kt`
- [ ] Implementar estrategia de retry exponencial
- [ ] Tests de fallback SQLite ↔ MongoDB
- [ ] Tests de sincronización pendiente
- [ ] Logging detallado de operaciones duales
- [ ] Commit: `feat(sync): Implement dual persistence with automatic fallback`

---

### **FASE 5: Integración Firebase + ViewModel (2-3 días)**

#### Objetivo
Integrar autenticación Firebase y actualizar ViewModel para usar persistencia dual.

#### 5.1 Configurar Firebase Authentication
```kotlin
package jc.dam.damiandice.auth

import com.google.firebase.auth.FirebaseAuth
import com.google.firebase.auth.FirebaseUser
import kotlinx.coroutines.tasks.await

class FirebaseAuthManager {
    private val auth = FirebaseAuth.getInstance()
    
    suspend fun signInAnonymously(): Result<FirebaseUser?> {
        return try {
            val result = auth.signInAnonymously().await()
            Result.success(result.user)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    suspend fun signOut(): Result<Unit> {
        return try {
            auth.signOut()
            Result.success(Unit)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
    
    fun getCurrentUser(): FirebaseUser? = auth.currentUser
    
    val isAuthenticated: Boolean
        get() = auth.currentUser != null
}
```

#### 5.2 Actualizar MyViewModel
```kotlin
// En MyViewModel.kt - Agregar campos

private val authManager = FirebaseAuthManager()
private val dualPersistence = ControllerDualPersistence(db, mongoDb)

var syncStatus: MutableLiveData<SyncStatus> = MutableLiveData(SyncStatus.IDLE)

init {
    // ... código existente ...
    
    // Inicializar autenticación
    viewModelScope.launch {
        authManager.signInAnonymously().onSuccess { user ->
            user?.let {
                Log.d(TAG_LOG, "Firebase user: ${it.uid}")
                observeRemoteHighScore(it.uid)
            }
        }
    }
    
    // Iniciar sincronización periódica
    setupPeriodicSync()
}

fun esRecord(posibleRecord: Int) {
    if (posibleRecord > RondasSuperadas.record.value) {
        val userId = authManager.getCurrentUser()?.uid ?: "anonymous"
        
        // Guardar localmente (SQLite - existente)
        db.insertarPuntuacion(posibleRecord, LocalDateTime.now().toString())
        
        // Crear sesión para MongoDB
        val session = GameSession().apply {
            this.userId = userId
            this.totalScore = posibleRecord
            this.sessionDate = LocalDateTime.now().toString()
            this.gameSequence = Datos.secuenciaMaquina.toString()
        }
        
        // Guardar en dual persistence
        viewModelScope.launch {
            dualPersistence.saveGameSession(session)
                .onSuccess {
                    Log.d(TAG_LOG, "Session saved to both storages")
                }
                .onFailure { error ->
                    Log.e(TAG_LOG, "Session save failed: ${error.message}")
                }
        }
        
        RondasSuperadas.record.value = posibleRecord
        Log.d(TAG_LOG, "Es record")
    }
}

private fun observeRemoteHighScore(userId: String) {
    dualPersistence.observeHighScore(userId)
        .onEach { remoteScore ->
            if (remoteScore > RondasSuperadas.record.value) {
                RondasSuperadas.record.value = remoteScore
                Log.d(TAG_LOG, "Updated from remote: $remoteScore")
            }
        }
        .launchIn(viewModelScope)
}

private fun setupPeriodicSync() {
    val syncWork = PeriodicWorkRequestBuilder<SyncWorker>(
        15, TimeUnit.MINUTES
    )
        .setBackoffCriteria(
            BackoffPolicy.EXPONENTIAL,
            WorkRequest.DEFAULT_BACKOFF_DELAY_MILLIS,
            TimeUnit.MILLISECONDS
        )
        .build()
    
    WorkManager.getInstance(context).enqueueUniquePeriodicWork(
        "mongodb_sync",
        ExistingPeriodicWorkPolicy.KEEP,
        syncWork
    )
}
```

#### 5.3 Implementar SyncWorker
```kotlin
package jc.dam.damiandice.workers

import android.content.Context
import android.util.Log
import androidx.work.CoroutineWorker
import androidx.work.WorkerParameters
import com.google.firebase.auth.FirebaseAuth
import jc.dam.damiandice.data.controllers.ControllerDualPersistence
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

class SyncWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    
    private val TAG = "SyncWorker"
    
    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        try {
            val userId = FirebaseAuth.getInstance().currentUser?.uid
                ?: return@withContext Result.retry()
            
            Log.d(TAG, "Starting sync for user: $userId")
            
            // Obtener instancia de controlador (inyección de dependencias)
            val dualPersistence = getDualPersistence()
            
            // Realizar sincronización
            val syncResult = dualPersistence.syncPendingData(userId)
            
            return@withContext when {
                syncResult.isSuccess -> {
                    Log.d(TAG, "Sync completed successfully")
                    Result.success()
                }
                else -> {
                    Log.e(TAG, "Sync failed: ${syncResult.exceptionOrNull()}")
                    Result.retry()
                }
            }
        } catch (e: Exception) {
            Log.e(TAG, "Worker error", e)
            Result.retry()
        }
    }
    
    private fun getDualPersistence(): ControllerDualPersistence {
        // Implementar inyección de dependencias
        // Por ahora, retorna instancia global
        return GlobalDependencies.dualPersistence
    }
}
```

#### 5.4 Tareas Específicas
- [ ] Crear `auth/FirebaseAuthManager.kt`
- [ ] Actualizar `MyViewModel.kt` con Firebase
- [ ] Crear `workers/SyncWorker.kt`
- [ ] Configurar `google-services.json`
- [ ] Tests de integración Firebase
- [ ] Configurar permisos en `AndroidManifest.xml`
- [ ] Commit: `feat(firebase): Integrate Firebase Auth and dual persistence in ViewModel`

---

### **FASE 6: Testing, Seguridad y Rollback (2 días)**

#### Objetivo
Garantizar calidad, seguridad y plan de contingencia.

#### 6.1 Tests Unitarios
```kotlin
package jc.dam.damiandice.data.controllers

import io.realm.kotlin.Realm
import jc.dam.damiandice.data.models.GameSession
import kotlinx.coroutines.test.runTest
import org.junit.Before
import org.junit.Test
import kotlin.test.assertEquals
import kotlin.test.assertTrue

class ControllerMongoDBTest {
    
    private lateinit var controller: ControllerMongoDB
    
    @Before
    fun setup() = runTest {
        controller = ControllerMongoDB()
        controller.initialize()
    }
    
    @Test
    fun `saveGameSession should return success`() = runTest {
        val session = GameSession().apply {
            userId = "test-user"
            totalScore = 100
        }
        
        val result = controller.saveGameSession(session)
        
        assertTrue(result.isSuccess)
        assertTrue(result.getOrNull()?.isNotEmpty() ?: false)
    }
    
    @Test
    fun `getHighScore should return maximum score`() = runTest {
        val session1 = GameSession().apply {
            userId = "test"
            totalScore = 50
        }
        val session2 = GameSession().apply {
            userId = "test"
            totalScore = 100
        }
        
        controller.saveGameSession(session1)
        controller.saveGameSession(session2)
        
        val highScore = controller.getHighScore("test")
        
        assertEquals(100, highScore.getOrNull())
    }
    
    @Test
    fun `observeHighScore should emit values`() = runTest {
        val session = GameSession().apply {
            userId = "observer-test"
            totalScore = 75
        }
        
        controller.saveGameSession(session)
        
        var emittedValue = 0
        controller.observeHighScore("observer-test")
            .take(1)
            .collect { emittedValue = it }
        
        assertEquals(75, emittedValue)
    }
}
```

#### 6.2 Tests de Integración
```kotlin
class DualPersistenceIntegrationTest {
    
    @Test
    fun `should fallback to SQLite when MongoDB fails`() = runTest {
        val mockedMongoDB = mockk<ControllerMongoDB> {
            coEvery { saveGameSession(any()) } throws Exception("MongoDB unavailable")
        }
        
        val dualPersistence = ControllerDualPersistence(sqliteDb, mockedMongoDB)
        val session = GameSession().apply {
            userId = "fallback-test"
            totalScore = 50
        }
        
        val result = dualPersistence.saveGameSession(session)
        
        assertTrue(result.isSuccess)
        // Verificar que se guardó en SQLite
        verify { sqliteDb.insertarPuntuacion(50, any()) }
    }
    
    @Test
    fun `should mark session as local-only on MongoDB failure`() = runTest {
        val session = GameSession().apply {
            userId = "sync-test"
            totalScore = 100
            isLocalOnly = false
        }
        
        // Simular fallo de MongoDB
        dualPersistence.saveGameSession(session)
        
        assertEquals(true, session.isLocalOnly)
    }
}
```

#### 6.3 Feature Flags
```kotlin
// BuildConfig configuration
object PersistenceConfig {
    enum class Strategy {
        SQLITE_ONLY,
        MONGODB_ONLY,
        DUAL
    }
    
    val strategy: Strategy = when {
        BuildConfig.DEBUG -> Strategy.DUAL
        BuildConfig.FLAVOR == "beta" -> Strategy.DUAL
        else -> Strategy.SQLITE_ONLY
    }
    
    val isSyncEnabled: Boolean
        get() = strategy in listOf(Strategy.DUAL, Strategy.MONGODB_ONLY)
}
```

#### 6.4 Firestore Security Rules
```javascript
// firestore.rules
rules_version = '2';

service cloud.firestore {
  match /databases/{database}/documents {
    
    // Reglas para gameSessions
    match /users/{userId}/gameSessions/{sessionId} {
      allow read, write: if request.auth.uid == userId;
      allow delete: if request.auth.uid == userId
        && request.time < timestamp.value(resource.data.createdAt) + duration.value(90, 'd');
    }
    
    // Reglas para estadísticas
    match /users/{userId}/statistics/{docId} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId
        && request.resource.data.keys().hasAll(['bestScore', 'totalSessions']);
    }
  }
}
```

#### 6.5 Plan de Rollback
```markdown
## Estrategia de Rollback

### Si MongoDB falla en producción:

1. **Desactivar MongoDB sin redeploying**:
   ```kotlin
   // En PersistenceConfig
   val strategy: Strategy = Strategy.SQLITE_ONLY
   ```

2. **Revertir rama release**:
   ```bash
   git checkout release/1.0
   git pull
   # Deploy versión anterior
   ```

3. **Post-mortem**:
   - Analizar logs de SyncWorker
   - Revisar errores en Firestore
   - Documentar causas en wiki

### Si hay corrupción de datos:
- SQLite permanece intacto (fuente de verdad)
- Reimport desde SQLite a MongoDB
- No hay pérdida de datos

### Timeline máximo de rollback: 30 minutos
```

#### 6.6 Tareas Específicas
- [ ] Implementar tests unitarios completos
- [ ] Implementar tests de integración
- [ ] Cobertura de testing ≥ 80%
- [ ] Configurar Firestore Security Rules
- [ ] Implementar feature flags
- [ ] Documentar procedure de rollback
- [ ] Validación end-to-end manual
- [ ] Commit: `test(mongodb): Complete testing and security setup`

---

## 🔍 Validación Post-Implementación

### Checklist Funcional
- [ ] App inicia sin errores
- [ ] Juego funciona exactamente igual que antes
- [ ] Récords se guardan en SQLite
- [ ] Récords se guardan en MongoDB
- [ ] Sincronización periódica funciona
- [ ] Fallback a SQLite cuando MongoDB falla
- [ ] Firebase Auth inicializa correctamente
- [ ] No hay memory leaks en Realm
- [ ] Battery consumption normal

### Checklist Performance
- [ ] Startup time ≤ 3 segundos
- [ ] Save game session ≤ 500ms
- [ ] Query high score ≤ 100ms
- [ ] Sync worker ≤ 5 segundos
- [ ] Memory usage ≤ 200MB

### Checklist Seguridad
- [ ] Firestore Rules están en lugar
- [ ] No hay datos sensibles en logs
- [ ] SQLite está encriptado (futuro)
- [ ] Firebase Auth segura
- [ ] No hay hardcoded credentials

---

## 📚 Recursos y Referencias

### Documentación Oficial
- [Realm Kotlin Documentation](https://www.mongodb.com/docs/realm/sdk/kotlin/)
- [Firebase Authentication](https://firebase.google.com/docs/auth)
- [Android WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
- [Jetpack Compose](https://developer.android.com/jetpack/compose)

### Libros y Tutoriales
- "Kotlin Coroutines" by Marko Miličević
- "Android Architecture Components" by Google Developers

---

## 📞 Contacto y Soporte

**Lead Developer**: [Nombre]  
**Tech Lead**: [Nombre]  
**QA Lead**: [Nombre]

Para preguntas técnicas durante la implementación:
1. Revisar documentación en `plan/`
2. Abrir issue en repositorio
3. Contactar al equipo en Slack

---

**Última actualización**: 19 de Enero, 2026  
**Versión**: 2.0  
**Estado**: LISTO PARA IMPLEMENTACIÓN

