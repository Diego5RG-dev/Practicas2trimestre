# 🚀 Quick Reference: MongoDB Integration

**Guía de Bolsillo para Implementación Rápida**

---

## 📌 Estructura de Fases de un Vistazo

```
┌─ FASE 1 (2 días) ─────────────────────────────┐
│ Setup Gradle, dependencias, plugins           │
│ ✅ Realm, Firebase Auth, Coroutines presentes │
└────────────────────────────────────────────────┘
                    ↓
┌─ FASE 2 (2 días) ─────────────────────────────┐
│ Modelos Realm: GameSession, GameRound, Stats  │
│ Mappers para conversión de datos             │
└────────────────────────────────────────────────┘
                    ↓
┌─ FASE 3 (3 días) ─────────────────────────────┐
│ Interface IDataController                     │
│ ControllerMongoDB con CRUD + Flow observables │
└────────────────────────────────────────────────┘
                    ↓
┌─ FASE 4 (3 días) ─────────────────────────────┐
│ ControllerDualPersistence (SQLite + MongoDB)  │
│ Fallback automático, retry exponencial        │
└────────────────────────────────────────────────┘
                    ↓
┌─ FASE 5 (2-3 días) ───────────────────────────┐
│ Firebase Auth + MyViewModel integration       │
│ SyncWorker para sincronización periódica      │
└────────────────────────────────────────────────┘
                    ↓
┌─ FASE 6 (2 días) ─────────────────────────────┐
│ Tests, Seguridad (Firestore Rules), Rollback  │
│ Validación end-to-end                        │
└────────────────────────────────────────────────┘
```

---

## 🔧 Comandos Esenciales

### Crear Feature Branch
```bash
# Actualizar develop
git checkout develop && git pull origin develop

# Para Fase 1
git checkout -b feature/mongodb-setup

# Para otras fases
git checkout -b feature/mongodb-models
git checkout -b feature/mongodb-data-layer
git checkout -b feature/mongodb-dual-persistence
git checkout -b feature/mongodb-viewmodel-integration
git checkout -b feature/mongodb-testing-security
```

### Build & Test
```bash
# Clean build
./gradlew clean

# Compilar debug
./gradlew assembleDebug

# Ejecutar tests
./gradlew test

# Ejecutar tests instrumentados
./gradlew connectedAndroidTest

# Build release
./gradlew bundleRelease
```

### Git Workflow
```bash
# Commits siguiendo convención
git commit -m "feat(mongodb): Descripción"
git commit -m "fix(sync): Descripción"
git commit -m "test(data): Descripción"

# Push a feature branch
git push origin feature/nombre

# Crear Pull Request en GitHub
# → Review → Merge a develop

# Después de merge
git checkout develop && git pull
```

---

## 📂 Estructura de Carpetas a Crear

```
app/src/main/java/jc/dam/damiandice/
├── data/                           # ⭐ NUEVA
│   ├── models/                     # ⭐ NUEVA
│   │   ├── GameSession.kt
│   │   ├── GameRound.kt
│   │   ├── PlayerStatistics.kt
│   │   └── SyncMetadata.kt
│   ├── controllers/                # ⭐ NUEVA
│   │   ├── IDataController.kt
│   │   ├── ControllerMongoDB.kt
│   │   └── ControllerDualPersistence.kt
│   ├── repositories/               # ⭐ NUEVA
│   │   ├── GameRepository.kt
│   │   └── StatisticsRepository.kt
│   └── mappers/                    # ⭐ NUEVA
│       ├── GameSessionMapper.kt
│       └── StatisticsMapper.kt
├── workers/                        # ⭐ NUEVA
│   └── SyncWorker.kt
├── auth/                           # ⭐ NUEVA
│   └── FirebaseAuthManager.kt
└── [archivos existentes sin cambios]
```

---

## 💻 Snippets Clave

### GameSession.kt (Modelo Realm)
```kotlin
@PrimaryKey var _id: ObjectId = ObjectId()
var userId: String = ""
var totalScore: Int = 0
var gameSequence: String = ""  // JSON
var isLocalOnly: Boolean = false
var syncedAt: String? = null
```

### IDataController Interface
```kotlin
interface IDataController {
    suspend fun saveGameSession(session: GameSession): Result<String>
    suspend fun getHighScore(userId: String): Result<Int>
    fun observeHighScore(userId: String): Flow<Int>
    suspend fun syncWithCloud(userId: String): Result<Unit>
}
```

### Guardar en Dual Persistence
```kotlin
// Desde MyViewModel.esRecord()
val session = GameSession().apply {
    userId = currentUser?.uid ?: "anonymous"
    totalScore = score
    sessionDate = LocalDateTime.now().toString()
}

viewModelScope.launch {
    dualPersistence.saveGameSession(session)
}
```

### SyncWorker Básico
```kotlin
class SyncWorker(context: Context, params: WorkerParameters) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result {
        val userId = FirebaseAuth.getInstance().currentUser?.uid ?: return Result.retry()
        return dualPersistence.syncPendingData(userId)
            .let { if (it.isSuccess) Result.success() else Result.retry() }
    }
}
```

---

## 🔑 Decisiones Arquitectónicas

| Decisión | Alternativa | Por Qué |
|----------|-----------|--------|
| Realm local + Cloud manual | Realm Sync (pago) | Control, costo |
| Fallback SQLite | Datos perdidos | Confiabilidad |
| Sync periódico 15min | Sincronización inmediata | Batería |
| Flow observables | Polling | Performance |
| Firebase Auth anónimo | Sin autenticación | Datos por usuario |

---

## ⚠️ Errores Comunes y Soluciones

### Error: "Realm not initialized"
```kotlin
// ❌ Incorrecto
val realm = Realm.open()  // Bloqueante en main thread

// ✅ Correcto
lateinit var realm: Realm
suspend fun initialize() {
    withContext(Dispatchers.IO) {
        realm = Realm.open()
    }
}
```

### Error: "Cannot query on closed Realm"
```kotlin
// ❌ Incorrecto
realm.close()
val result = realm.query<GameSession>().find()  // Error

// ✅ Correcto
val result = realm.query<GameSession>().find()
realm.close()
```

### Error: "Primary key already exists"
```kotlin
// ❌ Incorrecto
val session = GameSession()
session._id = ObjectId()  // Genera duplicados

// ✅ Correcto
val session = GameSession()  // ObjectId() se asigna automáticamente
```

---

## 📊 Métricas de Aceptación

| Métrica | Objetivo | Crítico |
|---------|----------|---------|
| Tiempo compilación | < 1 min | Sí |
| Tests passing | 100% | Sí |
| Cobertura código | ≥ 80% | Sí |
| Startup time | ≤ 3s | Sí |
| Memory (con Realm) | ≤ 200MB | Sí |
| Battery impact | Neutral | Sí |
| Backwards compat | 100% | Crítico |

---

## 🔐 Checklist de Seguridad

- [ ] No hardcoded credentials
- [ ] Firestore Rules configuradas
- [ ] Encriptación SQLite (futuro)
- [ ] No datos sensibles en logs
- [ ] Firebase Auth habilitado
- [ ] HTTPS para todas las conexiones
- [ ] Validación de entrada de datos
- [ ] Manejo seguro de excepciones

---

## 📱 Testing por Fase

### Fase 1: Verificar compilación
```bash
./gradlew assembleDebug --stacktrace
```

### Fase 2: Verificar modelos
```bash
./gradlew test --tests "*RealmModels*"
```

### Fase 3: Tests unitarios ControllerMongoDB
```bash
./gradlew test --tests "*ControllerMongoDB*"
```

### Fase 4: Tests de integración dual
```bash
./gradlew test --tests "*DualPersistence*"
```

### Fase 5: Tests de ViewModel
```bash
./gradlew test --tests "*MyViewModelTest*"
```

### Fase 6: Tests end-to-end
```bash
./gradlew connectedAndroidTest
```

---

## 🎯 Definición de Listo (Definition of Done)

Cada fase está "lista" cuando:

✅ Todos los tests pasan  
✅ Cobertura ≥ 80%  
✅ Documentación actualizada  
✅ Code review aprobado  
✅ Pull Request mergeado a `develop`  
✅ No hay regressions  
✅ Performance aceptable  
✅ Commits limpios y bien documentados  

---

## 🆘 Troubleshooting Rápido

### App no compila después de agregar Realm
```bash
# Solución: Limpiar Gradle
./gradlew clean
./gradlew --refresh-dependencies
```

### Realm queries muy lentas
```kotlin
// Usar índices
class GameSession : RealmObject {
    @PrimaryKey var _id: ObjectId = ObjectId()
    @Index var userId: String = ""  // ← Agregar @Index
}
```

### Firebase Auth no funciona en emulador
```bash
# Verificar que Firebase está configurado
# Descargar google-services.json desde Firebase Console
# Colocar en app/
```

### SyncWorker nunca se ejecuta
```kotlin
// Verificar que WorkManager está habilitado
// En AndroidManifest.xml
<provider android:name="androidx.work.impl.WorkManagerInitializer"
    android:authorities="jc.dam.damiandice.workmanager-init" />
```

---

## 📚 Lectura Recomendada en Orden

1. **Este documento** (5 min)
2. `PLAN_MONGODB_DETALLADO.md` (20 min)
3. `README.md` sección MongoDB (10 min)
4. Documentación oficial Realm Kotlin (30 min)
5. Documentación Firebase Auth (20 min)
6. Documentación Android WorkManager (20 min)

**Tiempo total**: ~1h 25 min

---

## 🚨 Información de Emergencia

### Si todo se quiebra
```bash
# 1. Revertir últimos commits
git reset --hard HEAD~1

# 2. Volver a develop limpio
git checkout develop
git pull origin develop

# 3. Contactar al tech lead
```

### Rollback de producción
```bash
# 1. Desactivar MongoDB en PersistenceConfig
val strategy: Strategy = Strategy.SQLITE_ONLY

# 2. O revertir a release anterior
git checkout release/1.0
git pull
```

---

**Última actualización**: 19 de Enero, 2026  
**Versión**: 1.0 - Quick Reference

