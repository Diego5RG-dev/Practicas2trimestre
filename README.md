# Plan de Implementación: Integración de MongoDB

## 1. Introducción

Este documento describe el plan para integrar MongoDB en la aplicación Damian Dice. El objetivo es añadir un nuevo sistema de persistencia de datos basado en MongoDB para guardar los récords, manteniendo la implementación existente con SQLite.

## 2. Requisitos

*   Guardar los récords de las partidas en una base de datos MongoDB.
*   Mantener el sistema actual de guardado de datos en SQLite.
*   Ambos sistemas de persistencia coexistirán. Al guardar un nuevo récord, se escribirá tanto en SQLite como en MongoDB.

## 3. Pasos de Implementación

### Fase 1: Configuración de Dependencias

1.  **Añadir dependencias de Realm y Firebase**:
    *   Modificar `gradle/libs.versions.toml` para añadir las librerías de `io.realm.kotlin`, `firebase-auth`, `firebase-bom` y `kotlinx-coroutines`.
2.  **Configurar plugins de Gradle**:
    *   Actualizar `app/build.gradle.kts` para incluir el plugin `io.realm.kotlin`.
3.  **Sincronizar Gradle**:
    *   Ejecutar `./gradlew assembleDebug` para asegurar que no hay conflictos de dependencias.

### Fase 2: Diseño de Modelos de Datos

1.  **Crear el modelo de datos para MongoDB**:
    *   Definir la clase `GameSession.kt` que representará una partida en MongoDB. Incluirá campos como `puntuacion`, `fecha`, `userId`, etc.

    ```kotlin
    // app/src/main/java/jc/dam/damiandice/data/models/GameSession.kt
    package jc.dam.damiandice.data.models

    import io.realm.kotlin.types.RealmObject
    import io.realm.kotlin.types.annotations.PrimaryKey
    import org.mongodb.kbson.ObjectId

    class GameSession : RealmObject {
        @PrimaryKey
        var _id: ObjectId = ObjectId()
        var userId: String = ""
        var score: Int = 0
        var date: String = ""
    }
    ```

### Fase 3: Implementación del Controlador MongoDB

1.  **Crear el controlador de MongoDB**:
    *   Implementar `ControllerMongoDB.kt`, que se encargará de las operaciones de escritura y lectura en la base de datos MongoDB.

    ```kotlin
    // app/src/main/java/jc/dam/damiandice/data/controllers/ControllerMongoDB.kt
    package jc.dam.damiandice.data.controllers

    import io.realm.kotlin.Realm
    import io.realm.kotlin.ext.query
    import jc.dam.damiandice.data.models.GameSession

    class ControllerMongoDB {
        private val realm: Realm = Realm.open() // Simplified for plan

        suspend fun insertGameSession(session: GameSession) {
            realm.write {
                copyToRealm(session)
            }
        }

        fun getHighScore(): Int {
            return realm.query<GameSession>().find().maxOfOrNull { it.score } ?: 0
        }

        fun close() {
            realm.close()
        }
    }
    ```

### Fase 4: Integración con ViewModel

1.  **Inyectar `ControllerMongoDB` en `MyViewModel`**:
    *   Modificar el constructor de `MyViewModel` para que también reciba una instancia de `ControllerMongoDB`.
2.  **Actualizar la lógica de guardado**:
    *   En el método `esRecord` de `MyViewModel`, además de llamar a `db.insertarPuntuacion` (para SQLite), se llamará al método para insertar los datos en MongoDB.

    ```kotlin
    // En MyViewModel.kt
    fun esRecord(posibleRecord: Int) {
        if (posibleRecord > RondasSuperadas.record.value) {
            // Guardar en SQLite (existente)
            db.insertarPuntuacion(posibleRecord, LocalDateTime.now().toString())
            
            // Nuevo: Guardar en MongoDB
            val session = GameSession().apply {
                score = posibleRecord
                date = LocalDateTime.now().toString()
                // userId se asignará después de implementar autenticación
            }
            // Se necesitará una corrutina para llamar a insertGameSession
            // viewModelScope.launch { mongoDb.insertGameSession(session) }

            RondasSuperadas.record.value = posibleRecord
            Log.d("_PREF", "Es record")
        } else {
            Log.d("_PREF", "No es record")
        }
    }
    ```
3. **Lectura de datos**:
    * El método `obtenerRecord` seguirá obteniendo el récord desde SQLite para mantener el comportamiento actual de la app. La lectura desde MongoDB se podrá implementar en el futuro para funcionalidades adicionales.

# Damian Dice

Damian Dice is a simple and addictive memory game for Android, inspired by the classic game "Simon Says." The goal is to watch a sequence of colors light up and then repeat it in the correct order. Test your memory and see how many rounds you can beat!

## How to Play

1.  **Start the game.**
2.  Carefully watch the sequence of colors as they light up.
3.  Repeat the sequence by tapping the colors in the same order.
4.  If you get it right, the sequence will get one step longer.
5.  If you make a mistake, the game is over.
6.  Try to beat your high score!

## Features

*   Classic memory game gameplay.
*   Randomly generated sequences that increase in difficulty.
*   Clean and modern user interface built with Jetpack Compose.
*   Tracks the current score (rounds completed).
*   Saves and displays the all-time high score.

## Technical Details

*   **Language:** Kotlin
*   **UI:** Jetpack Compose
*   **Architecture:** Model-View-ViewModel (MVVM)
    *   `MyViewModel` contains all the game logic and manages the state.
    *   Uses `LiveData` and `mutableStateOf` to observe state changes and reactively update the UI.
*   **Data Persistence:** `SharedPreferences` is used to store the high score.

## Main Dependencies

*   Jetpack Compose
*   AndroidX Lifecycle (ViewModel, LiveData)
*   JUnit and Mockito for unit testing.

## How to Build and Run

1.  Clone this repository.
2.  Open the project in Android Studio.
3.  Sync the project with Gradle.
4.  Run the app on an Android emulator or a physical device.