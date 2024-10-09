# Weby Android Exercise - Speak Buddy

![](https://ibb.co.com/GM18tk1)
![](https://ibb.co.com/m6RTp0B)
![](https://ibb.co.com/B2wMfB9)


## Project Overview

This Android application is built using modern Android development practices and libraries. It demonstrates the implementation of a fact-related feature, likely displaying random facts to users. The project follows Clean Architecture principles, separating concerns into data, domain, and presentation layers.

## Project Structure

- app/
  - src/
    - androidTest/java/jp/speakbuddy/edisonandroidexercise/
      - FactViewModelInstrumentedTest.kt
      - HiltTestRunner.kt
      - presentation/fact/FactViewModelInstrumentedTest.kt
    - test/java/jp/speakbuddy/edisonandroidexercise/
      - FactViewModelTest.kt
      - presentation/fact/FactViewModelTest.kt
  - build.gradle.kts
- feature/
  - fact/
    - src/main/java/jp/speakbuddy/edisonandroidexercise/
      - FactViewModel.kt
- data/
  - src/main/java/jp/speakbuddy/edisonandroidexercise/di/
    - AppModule.kt
- testutils/
  - build.gradle.kts
- gradle/
  - libs.versions.toml

The project follows a modular architecture with separate modules for different concerns:

1. `app`: Main application module
2. `feature:fact`: Feature module for fact-related functionality
3. `data`: Data layer module
4. `testutils`: Test utilities module
## Architecture

The project implements Clean Architecture, which separates the application into three main layers:

### 1. Data Layer

The data layer is responsible for managing the app's data sources, such as APIs, databases, or local storage. It includes:

- Repositories: Implement the repository interfaces defined in the domain layer
- Data Sources: Handle data fetching and storage operations
- Models: Data transfer objects (DTOs) for network responses or database entities

### 2. Domain Layer

The domain layer contains the core business logic of the application. It is independent of other layers and includes:

- Entities: Core business objects
- Use Cases: Encapsulate and implement business rules
- Repository Interfaces: Define abstract methods for data operations

### 3. Presentation Layer

The presentation layer handles the UI and user interactions. It includes:

- ViewModels: Manage UI-related data and business logic
- UI Components: Jetpack Compose UI elements (e.g., FactScreen)
- State Holders: Represent the UI state

### Use Cases

Use cases (also known as interactors) represent the business logic of the application. They are part of the domain layer and encapsulate specific operations or flows within the app. For example, there might be a `GetRandomFactUseCase` that retrieves a random fact from the repository.

## Setup and Configuration

### Gradle Configuration

The project uses Kotlin DSL for Gradle build scripts (`build.gradle.kts`) and employs the `libs.versions.toml` file for centralized dependency management.

### Continuous Integration

The project includes a GitHub Actions workflow (`android.yml`) for continuous integration, performing tasks such as building the app, running tests, and potentially deploying the application.

## Testing

The project emphasizes testing, particularly instrumented tests:

### Instrumented Tests

Located in `app/src/androidTest/java/jp/speakbuddy/edisonandroidexercise/`:

1. `presentation/fact/FactViewModelInstrumentedTest.kt`: Tests for the FactViewModel
2. `presentation/fact/FactScreenTest.kt`: UI tests for the FactScreen
3. `HiltTestRunner.kt`: Custom test runner for Hilt dependency injection in tests
4. `presentation/fact/MainDispatcherRule.kt`: Rule for managing the main coroutine dispatcher in tests

### Hilt for Dependency Injection in Tests

The project uses Hilt for dependency injection, including in tests:

- `HiltTestRunner.kt`: Custom test runner for Hilt
- `HiltTestApplication.kt`: Custom application class for Hilt in tests

## Key Components

### FactScreen

The main feature of the app is the FactScreen, implemented in `app/src/main/java/jp/speakbuddy/edisonandroidexercise/presentation/fact/FactScreen.kt`. This is a Jetpack Compose UI component for displaying facts to the user.

### FactViewModel

While not directly visible in the provided file list, the presence of `FactViewModelInstrumentedTest.kt` suggests that there's a FactViewModel responsible for managing the UI state and business logic for the FactScreen. It likely interacts with use cases to fetch and process facts.

#### Custom Quiz Generation Endpoint

A new endpoint has been created using Python to generate quizzes. This endpoint utilizes both the OpenAI and Claude APIs to generate quizzes based on given facts. This allows for dynamic and intelligent quiz creation, enhancing the user experience with varied and relevant questions.

### Translation API

The Translation API is defined in `app/src/main/java/jp/speakbuddy/edisonandroidexercise/data/remote/TranslationApi.kt`. It provides functionality to translate text.

#### Custom Translation Endpoint

A new endpoint has been created using Go (Golang) to handle translations. This endpoint integrates with the Google Translate API, providing robust and accurate translation capabilities. This allows the app to offer multilingual support, enhancing accessibility for users across different languages.

### Integration in the App

These APIs are likely used in the data layer of the application, specifically in repository implementations. The repositories would use these APIs to fetch data, which would then be processed and passed up through use cases to the presentation layer.

For example:
- A `QuizRepository` might use the `QuizApi` to fetch quizzes based on facts displayed in the app.
- A `TranslationRepository` could use the `TranslationApi` to provide translations of facts or quiz questions, enabling multi-language support in the app.

The use of custom endpoints for both quiz generation and translation demonstrates a commitment to providing unique and high-quality features in the app. The integration of advanced AI models (OpenAI and Claude) for quiz generation and the use of a reliable translation service (Google Translate) showcases the app's sophisticated backend support.

## Development Practices

1. **Kotlin**: The project is written in Kotlin, as evidenced by the `.kt` file extensions.
2. **Clean Architecture**: Separation of concerns into data, domain, and presentation layers.
3. **Jetpack Compose**: Used for building the UI (FactScreen).
4. **MVVM Architecture**: Used within the presentation layer (FactViewModel).
5. **Use Cases**: Encapsulate business logic in the domain layer.
6. **Dependency Injection**: Hilt is used for dependency injection.
7. **Coroutines**: Used for asynchronous programming (implied by MainDispatcherRule).
8. **Testing**: Emphasis on instrumented tests for both ViewModel and UI components.

## Getting Started

To get started with this project:

1. Clone the repository
2. Open the project in Android Studio
3. Sync the project with Gradle files
4. Run the app on an emulator or physical device