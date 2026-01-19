# 🌐 Configuración de MongoDB Atlas

## 📋 Prerrequisitos

- [ ] Cuenta de MongoDB (crear en https://www.mongodb.com/cloud/atlas)
- [ ] Google Firebase Project (crear en https://console.firebase.google.com)
- [ ] Android Studio con SDK 31+

---

## 1️⃣ Crear Proyecto en MongoDB Atlas

### Paso 1: Registrarse

1. Ir a https://www.mongodb.com/cloud/atlas
2. Click en **"Try Free"**
3. Crear cuenta con email o GitHub
4. Verificar email
5. Completar información de organización

### Paso 2: Crear Cluster

1. En dashboard, click **"Create"**
2. Seleccionar opción gratuita (M0 - 512MB)
3. Cloud Provider: **Google Cloud**
4. Region: **europe-west1** (Irlanda - más cercana a España)
5. Click **"Create"**

**⏱️ Esperar 5-10 minutos para que se cree el cluster**

### Paso 3: Configurar Acceso

En la pantalla del cluster:

1. Click en **"Network Access"**
2. Click **"Add IP Address"**
3. Seleccionar **"Allow access from anywhere"** (0.0.0.0/0)
   - ⚠️ Solo para desarrollo. En producción usar IPs específicas
4. Click **"Confirm"**

### Paso 4: Crear Usuario de Base de Datos

1. Click en **"Database Access"**
2. Click **"Add New Database User"**
3. Username: `damian_dice_app`
4. Password: Generar contraseña fuerte
5. Click **"Add User"**

**Guardar estas credenciales - las usaremos después**

### Paso 5: Obtener Connection String

1. En el cluster, click **"Connect"**
2. Seleccionar **"Drivers"**
3. Language: **Kotlin/Java**
4. Copy connection string

Debería verse algo como:
```
mongodb+srv://damian_dice_app:<password>@damian-dice.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

---

## 2️⃣ Crear Proyecto en Firebase

### Paso 1: Crear Proyecto

1. Ir a https://console.firebase.google.com
2. Click **"Create a project"**
3. Nombre: `Damian Dice`
4. Deshabilitar Google Analytics (por ahora)
5. Click **"Create"**

### Paso 2: Registrar App Android

1. En el proyecto, click **"Android"**
2. Package name: `jc.dam.damiandice`
3. Debug SHA-1: 
   - En Android Studio: Build → Generate Signed Bundle/APK...
   - O en terminal:
   ```bash
   keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
   ```
4. Click **"Register app"**

### Paso 3: Descargar google-services.json

1. Click **"Download google-services.json"**
2. Guardar archivo en `/app/`
3. Este archivo se agregará a Git (contiene credenciales públicas)

### Paso 4: Habilitare Autenticación Anónima

1. En Firebase Console: **Authentication**
2. Click **"Get started"**
3. Seleccionar **"Anonymous"**
4. Click **"Enable"**

---

## 3️⃣ Conectar MongoDB Atlas con Realm

### Paso 1: Crear App en Realm

En MongoDB Atlas:

1. Click en **"Realm"** (en la barra lateral)
2. Click **"Create a new app"**
3. Name: `DamianDiceApp`
4. Asegurarse que el cluster esté seleccionado
5. Click **"Create Realm Application"**

### Paso 2: Obtener Realm App ID

1. En el App creado, copiar el **App ID**
2. Será algo como: `damiandice-xxxxx`

**Guardar este App ID - lo usaremos en la app**

### Paso 3: Configurar Reglas de Seguridad

En Realm:

1. Click **"Rules"**
2. Para colecciones `gameSessions`, `playerStatistics`, `gameRounds`:

```json
{
  "collection": "gameSessions",
  "rules": {
    "create": {
      "apply": true,
      "when": {
        "%%user.id": "%%root.userId"
      }
    },
    "read": {
      "apply": true,
      "when": {
        "%%user.id": "%%root.userId"
      }
    },
    "update": {
      "apply": true,
      "when": {
        "%%user.id": "%%root.userId"
      }
    },
    "delete": {
      "apply": true,
      "when": {
        "%%user.id": "%%root.userId"
      }
    }
  }
}
```

---

## 4️⃣ Configuración en la App Android

### Paso 1: Crear archivo de configuración

Crear: `/app/src/main/res/values/mongodb_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="realm_app_id">YOUR_REALM_APP_ID_HERE</string>
    <string name="mongodb_uri">YOUR_MONGODB_CONNECTION_STRING</string>
</resources>
```

**Reemplazar**:
- `YOUR_REALM_APP_ID_HERE`: El App ID de Realm obtenido anteriormente
- `YOUR_MONGODB_CONNECTION_STRING`: Connection string de MongoDB Atlas

### Paso 2: Agregar google-services.json

Copiar el archivo `google-services.json` descargado de Firebase al directorio `/app/`

Estructura:
```
app/
├── google-services.json     ← Aquí
├── build.gradle.kts
└── src/
```

### Paso 3: Crear archivo de inicialización

Crear: `/app/src/main/java/jc/dam/damiandice/firebase/FirebaseInitializer.kt`

```kotlin
package jc.dam.damiandice.firebase

import android.content.Context
import android.util.Log
import com.google.firebase.Firebase
import com.google.firebase.auth.auth
import io.realm.kotlin.mongodb.sync.SyncConfiguration

object FirebaseInitializer {
    
    private val TAG = "FirebaseInitializer"
    
    fun initializeFirebaseAuth() {
        try {
            val auth = Firebase.auth
            
            // Autenticación anónima
            auth.signInAnonymously()
                .addOnCompleteListener { task ->
                    if (task.isSuccessful) {
                        val user = auth.currentUser
                        Log.d(TAG, "Autenticación anónima exitosa: ${user?.uid}")
                    } else {
                        Log.e(TAG, "Error en autenticación: ${task.exception}")
                    }
                }
        } catch (e: Exception) {
            Log.e(TAG, "Error inicializando Firebase: ${e.message}")
        }
    }
}
```

---

## 5️⃣ Colecciones en MongoDB

Las siguientes colecciones se crearán automáticamente al insertar documentos:

### Colección: `gameSessions`

```json
{
  "_id": ObjectId("..."),
  "userId": "firebase_uid",
  "sessionId": "...",
  "score": 25,
  "roundsCompleted": 25,
  "duration": 45000,
  "startedAt": 1705248000000,
  "endedAt": 1705248045000,
  "gameStatus": "COMPLETED",
  "sequence": "[0,1,2,0,1,2,...]",
  "cloudSyncedAt": 1705248060000,
  "isLocal": false
}
```

### Colección: `playerStatistics`

```json
{
  "_id": "firebase_uid",
  "userId": "firebase_uid",
  "totalGamesPlayed": 42,
  "totalRoundsCompleted": 850,
  "bestScore": 45,
  "averageScore": 28.5,
  "totalPlayTime": 3600000,
  "lastGameAt": 1705248045000,
  "createdAt": 1705200000000,
  "updatedAt": 1705248060000
}
```

### Colección: `gameRounds`

```json
{
  "_id": ObjectId("..."),
  "sessionId": "session_id",
  "roundNumber": 5,
  "sequenceLength": 5,
  "playerSequenceCorrect": true,
  "completedAt": 1705248030000
}
```

---

## 6️⃣ Verificación de Conexión

### Test 1: Comprobar Firebase

En `MainActivity.kt`:

```kotlin
import com.google.firebase.Firebase
import com.google.firebase.auth.auth

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    
    val user = Firebase.auth.currentUser
    Log.d("Firebase", "Usuario: ${user?.uid}")
}
```

### Test 2: Comprobar Realm

```kotlin
import io.realm.kotlin.Realm

val realm = Realm.open()
val testSession = GameSession().apply {
    userId = "test_user"
    score = 100
}

realm.write {
    copyToRealm(testSession)
}
Log.d("Realm", "Sesión guardada localmente")

realm.close()
```

---

## 📊 Monitoreo en MongoDB Atlas

Una vez que datos se sincronicen:

1. En MongoDB Atlas, ir a **Cluster → Collections**
2. Expandir `test` o `admin` database
3. Ver las colecciones creadas: `gameSessions`, `playerStatistics`
4. Click en colección para ver documentos

---

## 🔐 Checklist de Seguridad

- [ ] Connection string no está en código (usar archivo de configuración)
- [ ] Database user tiene permisos mínimos necesarios
- [ ] IP whitelist configurada (solo en desarrollo: 0.0.0.0/0)
- [ ] Reglas de Realm protegen acceso por usuario
- [ ] google-services.json en .gitignore (solo credenciales públicas se suben)
- [ ] Firebase Auth habilitado (autenticación anónima)

---

## 🆘 Troubleshooting

### Error: "Realm App not found"
- Verificar que Realm App ID sea correcto
- Checkear que el App esté en estado "Active" en Realm console

### Error: "Authentication failed"
- Verificar credenciales de usuario MongoDB
- Checkear que el usuario esté creado en Database Access

### Error: "Connection refused"
- Verificar que IP esté en whitelist (Network Access)
- Checkear conectividad a internet

### Error: "Invalid API key"
- google-services.json podría estar corrupto
- Descargar de nuevo desde Firebase Console

---

## 📚 Enlaces Útiles

- MongoDB Atlas: https://account.mongodb.com
- Firebase Console: https://console.firebase.google.com
- Realm Documentation: https://www.mongodb.com/docs/realm/sdk/kotlin/
- Firebase Auth: https://firebase.google.com/docs/auth


