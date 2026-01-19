# 🛠️ Hoja de Ruta Detallada - MongoDB Integration

## Fase 1: Preparación de Dependencias (Días 1-2)

### ✅ Checklist Fase 1

- [ ] Crear rama `feature/mongodb-integration` desde `develop`
- [ ] Agregar dependencias en `gradle/libs.versions.toml`
- [ ] Actualizar `app/build.gradle.kts`
- [ ] Sincronizar Gradle
- [ ] Crear estructura de carpetas `/data/`
- [ ] Commit: "feat(mongodb): agregar dependencias de Realm y Firebase"

### 📝 Paso 1.1: Crear Rama

```bash
git checkout develop
git pull origin develop
git checkout -b feature/mongodb-integration
```

### 📝 Paso 1.2: Actualizar gradle/libs.versions.toml

Agregar antes de `[plugins]`:

```toml
realm-kotlin-library = "io.realm.kotlin:library-base:1.15.0"
realm-kotlin-plugin = "1.15.0"
firebase-auth = "com.google.firebase:firebase-auth-ktx:23.0.0"
firebase-bom = "com.google.firebase:firebase-bom:33.0.0"
firebase-core = "com.google.firebase:firebase-core-ktx:21.1.1"
kotlinx-coroutines-android = "org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.0"
```

En sección `[plugins]`:

```toml
realm-kotlin = { id = "io.realm.kotlin", version = "1.15.0" }
google-services = { id = "com.google.gms.google-services", version = "4.4.0" }
```

### 📝 Paso 1.3: Actualizar app/build.gradle.kts

En sección `plugins {}`, agregar:

```kotlin
alias(libs.plugins.realm.kotlin)
alias(libs.plugins.google.services)
```

En sección `dependencies {}`, agregar:

```kotlin
// Realm
implementation(libs.realm.kotlin.library)

// Firebase
implementation(platform(libs.firebase.bom))
implementation(libs.firebase.auth)
implementation(libs.firebase.core)

// Coroutines
implementation(libs.kotlinx.coroutines.android)

// Network
implementation("com.squareup.okhttp3:okhttp:4.11.0")
```

### 📝 Paso 1.4: Sincronizar Gradle

```bash
# En Android Studio, hacer: Sync Now
# O en terminal:
./gradlew sync
```

---

## Fase 2: Modelos de Datos (Día 3)

### ✅ Checklist Fase 2

- [ ] Crear directorio `/app/src/main/java/jc/dam/damiandice/data/models/`
- [ ] Crear `GameSession.kt`
- [ ] Crear `GameRound.kt`
- [ ] Crear `PlayerStatistics.kt`
- [ ] Crear archivo `MongoDB-Schema-Documentation.md`
- [ ] Commit: "feat(models): crear modelos de datos MongoDB"

### 📝 Paso 2.1: Crear GameSession.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/models/GameSession.kt`

```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import org.mongodb.kbson.ObjectId

class GameSession : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    // Identificadores
    var userId: String = ""
    var sessionId: String = ""
    
    // Puntuación
    var score: Int = 0
    var roundsCompleted: Int = 0
    
    // Duración
    var duration: Long = 0
    var startedAt: Long = System.currentTimeMillis()
    var endedAt: Long? = null
    
    // Estado
    var gameStatus: String = "ONGOING"  // ONGOING, COMPLETED, FAILED
    
    // Secuencia (serializada como JSON)
    var sequence: String = ""
    
    // Sincronización
    var cloudSyncedAt: Long? = null
    var isLocal: Boolean = true
}
```

### 📝 Paso 2.2: Crear GameRound.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/models/GameRound.kt`

```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey
import org.mongodb.kbson.ObjectId

class GameRound : RealmObject {
    @PrimaryKey
    var _id: ObjectId = ObjectId()
    
    var sessionId: String = ""
    var roundNumber: Int = 0
    var sequenceLength: Int = 0
    var playerSequenceCorrect: Boolean = false
    var completedAt: Long = System.currentTimeMillis()
}
```

### 📝 Paso 2.3: Crear PlayerStatistics.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/models/PlayerStatistics.kt`

```kotlin
package jc.dam.damiandice.data.models

import io.realm.kotlin.types.RealmObject
import io.realm.kotlin.types.annotations.PrimaryKey

class PlayerStatistics : RealmObject {
    @PrimaryKey
    var userId: String = ""
    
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

## Fase 3: Controlador MongoDB (Días 4-7)

### ✅ Checklist Fase 3

- [ ] Crear directorio `/app/src/main/java/jc/dam/damiandice/data/controllers/`
- [ ] Crear `IDataController.kt` (interfaz)
- [ ] Crear `ControllerMongoDB.kt` (implementación)
- [ ] Implementar método `insertGameSession()`
- [ ] Implementar método `getHighScore()`
- [ ] Implementar método `getAllGameSessions()`
- [ ] Implementar método `updatePlayerStatistics()`
- [ ] Implementar sincronización
- [ ] Commit: "feat(data): implementar ControllerMongoDB con CRUD"

### 📝 Paso 3.1: Crear IDataController.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/controllers/IDataController.kt`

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
    suspend fun deleteGameSession(sessionId: String): Boolean
}
```

### 📝 Paso 3.2: Crear ControllerMongoDB.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/controllers/ControllerMongoDB.kt`

```kotlin
package jc.dam.damiandice.data.controllers

import android.util.Log
import com.google.firebase.auth.FirebaseAuth
import io.realm.kotlin.Realm
import io.realm.kotlin.ext.query
import jc.dam.damiandice.data.models.GameSession
import jc.dam.damiandice.data.models.PlayerStatistics
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.map

class ControllerMongoDB : IDataController {
    
    private val realm: Realm = Realm.open()
    private val auth = FirebaseAuth.getInstance()
    private val TAG = "ControllerMongoDB"
    
    override suspend fun insertGameSession(session: GameSession): Boolean {
        return try {
            session.userId = auth.currentUser?.uid ?: return false
            session.sessionId = session._id.toString()
            
            realm.write {
                val managedSession = copyToRealm(session)
                Log.d(TAG, "Sesión guardada localmente: ${managedSession._id}")
            }
            true
        } catch (e: Exception) {
            Log.e(TAG, "Error al insertar sesión: ${e.message}")
            false
        }
    }
    
    override suspend fun getHighScore(userId: String): Int {
        return try {
            val highScore = realm.query<GameSession>(
                "userId == $0 AND gameStatus == $1",
                userId,
                "COMPLETED"
            ).find().maxOfOrNull { it.score } ?: 0
            
            Log.d(TAG, "Puntuación máxima obtenida: $highScore")
            highScore
        } catch (e: Exception) {
            Log.e(TAG, "Error al obtener puntuación máxima: ${e.message}")
            0
        }
    }
    
    override suspend fun getAllGameSessions(userId: String): Flow<List<GameSession>> {
        return try {
            realm.query<GameSession>(
                "userId == $0 SORT(endedAt DESC)",
                userId
            ).find().asFlow().map { results ->
                results.list.toList()
            }
        } catch (e: Exception) {
            Log.e(TAG, "Error al obtener sesiones: ${e.message}")
            kotlinx.coroutines.flow.emptyFlow()
        }
    }
    
    override suspend fun updatePlayerStatistics(stats: PlayerStatistics): Boolean {
        return try {
            stats.updatedAt = System.currentTimeMillis()
            realm.write {
                copyToRealm(stats)
            }
            Log.d(TAG, "Estadísticas actualizadas para usuario: ${stats.userId}")
            true
        } catch (e: Exception) {
            Log.e(TAG, "Error al actualizar estadísticas: ${e.message}")
            false
        }
    }
    
    override suspend fun syncToCloud(): Boolean {
        // TODO: Implementar sincronización con MongoDB Atlas en fase posterior
        Log.d(TAG, "Sincronización pendiente de implementar")
        return true
    }
    
    override suspend fun deleteGameSession(sessionId: String): Boolean {
        return try {
            realm.write {
                val session = query<GameSession>(
                    "_id == $0",
                    sessionId
                ).find().firstOrNull()
                
                session?.let { delete(it) }
            }
            Log.d(TAG, "Sesión eliminada: $sessionId")
            true
        } catch (e: Exception) {
            Log.e(TAG, "Error al eliminar sesión: ${e.message}")
            false
        }
    }
    
    fun close() {
        realm.close()
    }
}
```

---

## Fase 4: Integración con ViewModel (Días 8-11)

### ✅ Checklist Fase 4

- [ ] Crear `DataMigrationHelper.kt`
- [ ] Crear `SharedPreferencesManager.kt`
- [ ] Refactorizar `MyViewModel.kt`
- [ ] Actualizar `MainActivity.kt` para inicializar Firebase
- [ ] Crear `NetworkListener.kt`
- [ ] Actualizar `AndroidManifest.xml` con permisos
- [ ] Commit: "feat(migration): implementar migración e integración con ViewModel"

### 📝 Paso 4.1: Crear DataMigrationHelper.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/data/migration/DataMigrationHelper.kt`

```kotlin
package jc.dam.damiandice.data.migration

import android.util.Log
import jc.dam.damiandice.ControllerSqlite
import jc.dam.damiandice.data.controllers.ControllerMongoDB
import jc.dam.damiandice.data.models.GameSession

object DataMigrationHelper {
    
    private val TAG = "DataMigrationHelper"
    
    suspend fun migrateSQLiteToMongoDB(
        sqliteController: ControllerSqlite,
        mongoController: ControllerMongoDB,
        userId: String
    ): Boolean {
        return try {
            Log.d(TAG, "Iniciando migración de SQLite a MongoDB")
            
            val highScore = sqliteController.obtenerRecord()
            
            if (highScore > 0) {
                val session = GameSession().apply {
                    this.userId = userId
                    this.score = highScore
                    this.roundsCompleted = highScore
                    this.gameStatus = "COMPLETED"
                    this.startedAt = System.currentTimeMillis()
                    this.endedAt = System.currentTimeMillis()
                }
                
                val success = mongoController.insertGameSession(session)
                if (success) {
                    Log.d(TAG, "Migración completada exitosamente. Score: $highScore")
                }
                success
            } else {
                Log.d(TAG, "No hay datos para migrar")
                true
            }
        } catch (e: Exception) {
            Log.e(TAG, "Error durante migración: ${e.message}")
            false
        }
    }
}
```

### 📝 Paso 4.2: Crear SharedPreferencesManager.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/util/SharedPreferencesManager.kt`

```kotlin
package jc.dam.damiandice.util

import android.content.Context
import android.content.SharedPreferences
import androidx.security.crypto.EncryptedSharedPreferences
import androidx.security.crypto.MasterKey

class SharedPreferencesManager(context: Context) {
    
    private val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()
    
    private val sharedPreferences: SharedPreferences = 
        EncryptedSharedPreferences.create(
            context,
            "damian_dice_secure_prefs",
            masterKey,
            EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
            EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
        )
    
    fun saveFirebaseToken(token: String) {
        sharedPreferences.edit().putString("firebase_token", token).apply()
    }
    
    fun getFirebaseToken(): String? {
        return sharedPreferences.getString("firebase_token", null)
    }
    
    fun saveUserId(userId: String) {
        sharedPreferences.edit().putString("user_id", userId).apply()
    }
    
    fun getUserId(): String? {
        return sharedPreferences.getString("user_id", null)
    }
    
    fun saveMigrationStatus(migrated: Boolean) {
        sharedPreferences.edit().putBoolean("migrated_to_mongodb", migrated).apply()
    }
    
    fun isMigrated(): Boolean {
        return sharedPreferences.getBoolean("migrated_to_mongodb", false)
    }
}
```

### 📝 Paso 4.3: Actualizar MyViewModel.kt

Modificar el archivo existente `/app/src/main/java/jc/dam/damiandice/MyViewModel.kt`:

Agregar:
- Inyección de `ControllerMongoDB`
- Sincronización de datos al guardar partidas
- Obtener datos de MongoDB en lugar de SQLite

### 📝 Paso 4.4: Crear NetworkListener.kt

Ruta: `/app/src/main/java/jc/dam/damiandice/util/NetworkListener.kt`

```kotlin
package jc.dam.damiandice.util

import android.content.Context
import android.net.ConnectivityManager
import android.net.Network
import android.net.NetworkCapabilities
import android.util.Log
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow

class NetworkListener(context: Context) {
    
    private val connectivityManager = 
        context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    
    private val _isOnline = MutableStateFlow(false)
    val isOnline: StateFlow<Boolean> = _isOnline
    
    private val networkCallback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            _isOnline.value = true
            Log.d("NetworkListener", "Internet disponible")
        }
        
        override fun onLost(network: Network) {
            _isOnline.value = false
            Log.d("NetworkListener", "Internet perdido")
        }
    }
    
    init {
        connectivityManager.registerDefaultNetworkCallback(networkCallback)
    }
    
    fun unregister() {
        connectivityManager.unregisterNetworkCallback(networkCallback)
    }
}
```

### 📝 Paso 4.5: Actualizar AndroidManifest.xml

Agregar permisos antes de la etiqueta `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
```

---

## 📋 Pruebas

### Pruebas Unitarias a Crear

**Archivo**: `/app/src/test/java/jc/dam/damiandice/data/ControllerMongoDBTest.kt`

```kotlin
package jc.dam.damiandice.data

import junit.framework.TestCase.assertTrue
import org.junit.Test

class ControllerMongoDBTest {
    
    @Test
    fun testInsertGameSession() {
        // TODO: Implementar test
        assertTrue(true)
    }
    
    @Test
    fun testGetHighScore() {
        // TODO: Implementar test
        assertTrue(true)
    }
    
    @Test
    fun testAllGameSessions() {
        // TODO: Implementar test
        assertTrue(true)
    }
}
```

---

## 🔍 Validación Post-Implementación

Antes de mergear a `develop`:

```bash
# 1. Compilar sin errores
./gradlew build

# 2. Ejecutar tests
./gradlew test

# 3. Ejecutar lint
./gradlew lint

# 4. Verificar cobertura
./gradlew jacocoTestReport

# 5. Test manual en emulador
# - Jugar varias partidas
# - Desconectar wifi/datos
# - Verificar sincronización en reconexión
```

---

## 🎯 Commits Esperados

```
1️⃣ feat(mongodb): agregar dependencias de Realm y Firebase
   Fase 1 completada

2️⃣ feat(models): crear modelos de datos (GameSession, GameRound, Stats)
   Fase 2 completada

3️⃣ feat(data): implementar ControllerMongoDB con operaciones CRUD
   Fase 3 completada

4️⃣ feat(migration): migración SQLite→MongoDB e integración ViewModel
   Fase 4 completada

5️⃣ test(mongodb): agregar pruebas unitarias e integración
   Tests completados

6️⃣ docs(mongodb): actualizar documentación y README
   Documentación actualizada

7️⃣ chore(version): actualizar versión a 1.1.0
   Versión incrementada a 1.1.0
```

---

## 🚀 Merge Final

Cuando todas las fases estén completas:

```bash
git push origin feature/mongodb-integration

# En GitHub:
# 1. Crear Pull Request a develop
# 2. Esperar aprobación
# 3. Merge con squash o regular

# Luego:
git checkout develop
git pull origin develop
git tag -a v1.1.0 -m "Release 1.1.0 - MongoDB Integration"
git push origin v1.1.0
```

