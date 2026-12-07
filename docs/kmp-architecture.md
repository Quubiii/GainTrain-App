# GainTrain - Kotlin Multiplatform application structure

## 1. Architecture Overview

The mobile client will be developed using Kotlin
Multiplatform (KMP) and Compose Multiplatform, enabling shared
application logic and user interface across both Android and iOS.

The application is divided into three logical layers:

- Presentation - UI, ViewModels and UI state management.
- Domain - domain models, repository interfaces and validation.
- Data - API communication, DTOs and repository implementations.

The proposed architecture follows MVVM, Repository Pattern
and a simplified Clean Architecture with a package-by-feature
structure.

## 2. Proposed Project Structure

```text
GainTrain/
├── androidApp/
├── iosApp/
├── shared/
│   ├── src/
│   │   ├── commonMain/
│   │   │   ├── kotlin/
│   │   │   │   └── com/gaintrain/
│   │   │   │       ├── app/
│   │   │   │       │   ├── App.kt
│   │   │   │       │   └── navigation/
│   │   │   │       │       ├── AppNavHost.kt
│   │   │   │       │       └── Routes.kt
│   │   │   │       │
│   │   │   │       ├── core/
│   │   │   │       │   ├── network/
│   │   │   │       │   ├── security/
│   │   │   │       │   ├── designsystem/
│   │   │   │       │   │   ├── theme/
│   │   │   │       │   │   └── components/
│   │   │   │       │   ├── model/
│   │   │   │       │   ├── common/
│   │   │   │       │   └── di/
│   │   │   │       │
│   │   │   │       └── feature/
│   │   │   │           ├── auth/
│   │   │   │           ├── dashboard/
│   │   │   │           ├── exercises/
│   │   │   │           ├── plans/
│   │   │   │           ├── schedule/
│   │   │   │           ├── sessions/
│   │   │   │           ├── history/
│   │   │   │           ├── groups/
│   │   │   │           ├── invitations/
│   │   │   │           ├── profile/
│   │   │   │           └── premium/
│   │   │   │
│   │   │   └── composeResources/
│   │   │       ├── drawable/
│   │   │       ├── font/
│   │   │       └── values/
│   │   │
│   │   ├── androidMain/
│   │   │   └── kotlin/
│   │   ├── iosMain/
│   │   │   └── kotlin/
│   │   └── commonTest/
│   │       └── kotlin/
│   │
│   └── build.gradle.kts
│
├── gradle/
│   └── libs.versions.toml
├── docs/
│   └── kmp-architecture.md
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── .gitignore
└── README.md
```

## 3. Source Sets and Resources

| Source set | Responsibility |
|---|---|
| `commonMain` | Shared UI, application logic, models and API communication |
| `androidMain` | Android-specific implementations |
| `iosMain` | iOS-specific implementations |
| `commonTest` | Shared unit tests and test fixtures |
| `composeResources` | Shared strings, fonts, icons and images |

## 4. Core Packages

| Package | Responsibility |
|---|---|
| `app` | Application entry point and navigation |
| `core/network` | HTTP client, API configuration and error handling |
| `core/security` | Authentication token storage interfaces |
| `core/designsystem` | Shared UI components, colors and typography |
| `core/model` | Domain models shared between multiple features |
| `core/common` | Common utilities and reusable application logic |
| `core/di` | Dependency injection configuration |

## 5. Feature Packages

| Feature | Responsibility |
|---|---|
| `auth` | Login, registration and authentication session management |
| `dashboard` | Main screen and upcoming workout overview |
| `exercises` | Exercise catalogue and custom exercise management |
| `plans` | Workout plan creation, editing and deletion |
| `schedule` | Single and recurring workout scheduling |
| `sessions` | Workout execution, performance recording and session status |
| `history` | Historical workout sessions and recorded results |
| `groups` | Group sessions and participant management |
| `invitations` | Sending, accepting and declining invitations |
| `profile` | User account, settings and privacy management |
| `premium` | Subscriptions and premium functionality |

## 6. Feature Structure

Each feature should follow a consistent structure, not to make a mess.
Proposed structure with an example:

Example: Workout Plans feature.

```text
feature/plans/
├── presentation/
│   ├── list/
│   │   ├── WorkoutPlanListScreen.kt
│   │   ├── WorkoutPlanListViewModel.kt
│   │   └── WorkoutPlanListUiState.kt
│   ├── details/
│   │   ├── WorkoutPlanDetailsScreen.kt
│   │   ├── WorkoutPlanDetailsViewModel.kt
│   │   └── WorkoutPlanDetailsUiState.kt
│   ├── editor/
│   │   ├── WorkoutPlanEditorScreen.kt
│   │   ├── WorkoutPlanEditorViewModel.kt
│   │   └── WorkoutPlanEditorUiState.kt
│   └── components/
│       ├── WorkoutPlanCard.kt
│       └── WorkoutTypeSelector.kt
│
├── domain/
│   ├── model/
│   │   ├── WorkoutPlan.kt
│   │   ├── StrengthTrainingPlan.kt
│   │   ├── RunningPlan.kt
│   │   ├── ClimbingPlan.kt
│   │   └── SwimmingPlan.kt
│   ├── repository/
│   │   └── WorkoutPlanRepository.kt
│   └── validation/
│       └── WorkoutPlanValidator.kt
│
└── data/
    ├── remote/
    │   └── WorkoutPlanApi.kt
    ├── dto/
    │   └── WorkoutPlanDto.kt
    ├── mapper/
    │   └── WorkoutPlanMapper.kt
    └── repository/
        └── WorkoutPlanRepositoryImpl.kt
```

Ofc not every feature requires all three layers, that's just for us to look when we code to omit making an unreadable mess.

## 7. Proposed Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin Multiplatform | Shared application code |
| Compose Multiplatform | Shared user interface |
| Material 3 | UI components |
| Ktor Client | REST API communication |
| kotlinx.serialization | JSON serialization |
| kotlinx.coroutines | Asynchronous operations |
| StateFlow | UI state management |
| Multiplatform ViewModel | Presentation logic |
| Navigation Compose | Application navigation |
| Manual DI or Koin | Dependency injection |
| kotlinx-datetime | Date and time handling |
| kotlin.test | Unit testing |
| Ktor MockEngine | API testing |
| Gradle Kotlin DSL | Build configuration |

## 8. Development Guidelines

- Keep platform-independent code in `commonMain`.
- Keep platform-specific implementations in the appropriate
  source sets.
- Organize application code by feature.
- Separate UI logic from data access.
- Do not call API endpoints directly from composable functions.
- Expose UI state from ViewModels using StateFlow.
- Use repository interfaces to abstract data sources.
- Use fake repositories during independent UI development.
- Use reusable components from the shared design system.
- Handle loading, empty, success and error states.
- Store authentication tokens using platform-specific secure storage.
- Keep authoritative business logic and authorization on the backend.
- Preserve historical workout data independently of current plans.
- Follow the agreed OpenAPI contract.
- Avoid unnecessary Gradle modules and architectural complexity.

## 9. Naming Conventions

While coding please look at the naming conventions, again, to maintain code readability and to avoid confusion.
Most of them are taken from official Kotlin resources.

FOR GITHUB STUFF try to use **Conventional Commits** and similar naming.

### 9.1. General Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Packages | lowercase | `feature.plans` |
| Classes | PascalCase | `WorkoutPlan` |
| Interfaces | PascalCase | `WorkoutPlanRepository` |
| Functions | camelCase | `getWorkoutPlans()` |
| Properties | camelCase | `plannedDuration` |
| Variables | camelCase | `selectedWorkoutType` |
| Constants | UPPER_SNAKE_CASE | `MAX_GROUP_SIZE` |
| Enum classes | PascalCase | `SessionStatus` |
| Enum entries | UPPER_SNAKE_CASE | `COMPLETED` |
| Kotlin files | PascalCase | `WorkoutPlan.kt` |
| Resource names | snake_case | `ic_workout.xml` |
| String resource keys | snake_case | `login_button` |
| Gradle modules | lowercase / kebab-case | `shared`, `core-network` |

### 9.2. Architectural Naming Conventions

Use proper suffixes as follows:

| Component | Naming pattern | Example |
|---|---|---|
| Screen | `<Feature>Screen` | `LoginScreen` |
| ViewModel | `<Feature>ViewModel` | `LoginViewModel` |
| UI State | `<Feature>UiState` | `LoginUiState` |
| UI Action | `<Feature>Action` | `LoginAction` |
| Repository interface | `<Entity>Repository` | `WorkoutPlanRepository` |
| Repository implementation | `<Entity>RepositoryImpl` | `WorkoutPlanRepositoryImpl` |
| Fake repository | `Fake<Entity>Repository` | `FakeWorkoutPlanRepository` |
| API service | `<Entity>Api` | `WorkoutPlanApi` |
| Data Transfer Object | `<Entity>Dto` | `WorkoutPlanDto` |
| Request DTO | `<Operation>Request` | `CreateWorkoutPlanRequest` |
| Response DTO | `<Operation>Response` | `LoginResponse` |
| Mapper | `<Entity>Mapper` | `WorkoutPlanMapper` |
| Validator | `<Entity>Validator` | `WorkoutPlanValidator` |
| Use Case | `<Action>UseCase` | `CreateWorkoutPlanUseCase` |
| Test class | `<ClassName>Test` | `WorkoutPlanValidatorTest` |

### 9.3. Compose Naming Conventions

For composable functions that represent UI elements use PascalCase:

Examples:

- `LoginScreen`
- `WorkoutPlanCard`
- `WorkoutTypeSelector`
- `LoadingIndicator`
- `DeleteConfirmationDialog`
- `PrimaryButton`

Regular Kotlin functions should use camelCase:

Examples:

- `validateInput()`
- `loadWorkoutPlans()`
- `submitWorkoutResults()`

### 9.4. Domain Terminology

Domain model names should remain consistent with the project
requirements and UML structural model defined in reports S1–S3:

Examples:

- `User`
- `WorkoutPlan`
- `StrengthTrainingPlan`
- `RunningPlan`
- `ClimbingPlan`
- `SwimmingPlan`
- `Exercise`
- `MuscleGroup`
- `PlannedExercise`
- `PlannedTrack`
- `WorkoutSession`
- `WorkoutSchedule`
- `SessionExercise`
- `CompletedTrack`
- `GroupSession`
- `GroupParticipant`
- `Invitation`
- `Subscription`

For example, `WorkoutSession` should not be referred to as
`TrainingSession` or `WorkoutInstance` in other parts of the
application without an explicit architectural reason.

### 9.5. Enumeration Naming

Enumeration values should follow the terminology defined
in the project's structural model.

```kotlin
enum class WorkoutType {
    STRENGTH,
    RUNNING,
    CLIMBING,
    SWIMMING
}

enum class SessionStatus {
    PENDING,
    COMPLETED,
    SKIPPED,
    CANCELLED,
    MISSED
}

enum class InvitationStatus {
    PENDING,
    ACCEPTED,
    DECLINED
}

enum class RecurrenceFrequency {
    DAILY,
    WEEKLY,
    SELECTED_WEEKDAYS
}

enum class SubscriptionStatus {
    FREE,
    ACTIVE,
    RENEWAL_CANCELLED,
    EXPIRED
}
```

### 9.6. Test Naming Conventions

Test functions should clearly describe the tested behaviour
and the expected result.

Suggested pattern:

`<method>_<condition>_<expectedResult>`

Examples:

- `validatePlan_emptyName_returnsError`
- `validateDuration_negativeValue_returnsError`
- `login_invalidCredentials_returnsError`
- `loadPlans_success_updatesUiState`

### 9.7. General Guidelines

- Use English for all source code identifiers.
- Prefer descriptive names over unnecessary abbreviations.
- Keep naming consistent across all features.
- Avoid redundant prefixes and suffixes.
- Use domain terminology defined in project documentation.
- Follow Kotlin conventions rather than backend naming conventions and do not confuse them.
- Map API field names to Kotlin properties using serialization
  annotations when necessary.

## 10. Client–Backend Responsibility Separation

### Kotlin Client

- User interface and navigation
- UI state management
- Client-side input validation
- REST API communication
- Secure token storage
- Displaying workout data and session statuses
- Handling network and API errors

### Django Backend

- Authentication and authorization
- Database management
- Authoritative data validation
- Workout session lifecycle management
- Recurring workout generation
- Group membership and invitation rules
- Historical data integrity
- Subscription management


## 11. Open Architectural Decisions

- Final Android and iOS target scope.
- Authentication token format.
- Manual dependency injection or Koin.
- REST API contract and DTO structure.
- Group session synchronization mechanism.
- Subscription payment integration.
- Compatible dependency versions.

## 12. General References

- [Kotlin Multiplatform](https://kotlinlang.org/docs/multiplatform.html)
- [Compose Multiplatform](https://www.jetbrains.com/compose-multiplatform/)
- [Android Architecture Recommendations](https://developer.android.com/topic/architecture/recommendations)
- [Ktor Client](https://ktor.io/docs/client.html)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [Kotlin Serialization](https://kotlinlang.org/docs/serialization.html)
  
## 13. Naming References

- [Official Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [Project Report S1 – Domain Description]
- [Project Report S2 – Requirements Specification]
- [Project Report S3 – Structural Model]
