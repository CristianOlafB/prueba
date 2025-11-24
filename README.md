classDiagram
    direction LR

    %% ===== Enum y modelos base =====
    class DeepLinkKind {
        <<enum>>
        NORMAL
        LIGERO
    }

    class DeepLinkStatus {
        <<enum>>
        RECEIVED
        VALIDATED
        CONSUMED
    }

    class AppDeepLink {
        <<interface>>
        +kind: DeepLinkKind
    }

    class PagoTdcDeepLink {
        +kind: DeepLinkKind
        +amount: Double?
    }

    class AdnDeepLink {
        +kind: DeepLinkKind
    }

    class AirTimeDeepLink {
        +kind: DeepLinkKind
        +phone: String?
    }

    AppDeepLink <|.. PagoTdcDeepLink
    AppDeepLink <|.. AdnDeepLink
    AppDeepLink <|.. AirTimeDeepLink

    class PendingDeepLink {
        +link: AppDeepLink
        +status: DeepLinkStatus
    }

    %% ===== Resultados de reglas =====
    class DeepLinkResult {
        <<sealed>>
    }

    class DLAllowed {
    }

    class DLBlocked {
        +reason: String?
    }

    class DLCustomRedirect {
        +routeName: String
    }

    DeepLinkResult <|-- DLAllowed
    DeepLinkResult <|-- DLBlocked
    DeepLinkResult <|-- DLCustomRedirect

    %% ===== Interfaces de servicios =====
    class SessionManager {
        <<interface>>
        +isLoggedIn(): Boolean
    }

    class SessionManagerImpl {
        -sharedPrefs: SharedPreferences
        +isLoggedIn(): Boolean
    }

    SessionManager <|.. SessionManagerImpl

    class DeepLinkStore {
        <<interface>>
        +get(): PendingDeepLink?
        +save(pending: PendingDeepLink)
        +clear()
        +updateStatus(status: DeepLinkStatus)
    }

    class DeepLinkStoreImpl {
        -sharedPrefs: SharedPreferences
        +get(): PendingDeepLink?
        +save(pending: PendingDeepLink)
        +clear()
        +updateStatus(status: DeepLinkStatus)
    }

    DeepLinkStore <|.. DeepLinkStoreImpl

    class AppNavigator {
        <<interface>>
        +goToLogin(fromDeepLink: Boolean)
        +goToHome()
        +goToPagoTdc(amount: Double?)
        +goToAirTime(phone: String?)
        +goToAdn()
        %% ...más métodos según tus pantallas
    }

    class AppNavigatorImpl {
        -navController: NavController
        +goToLogin(fromDeepLink: Boolean)
        +goToHome()
        +goToPagoTdc(amount: Double?)
        +goToAirTime(phone: String?)
        +goToAdn()
    }

    AppNavigator <|.. AppNavigatorImpl

    class DeepLinkParser {
        <<interface>>
        +parse(uri: Uri): AppDeepLink?
    }

    class DeepLinkParserImpl {
        +parse(uri: Uri): AppDeepLink?
    }

    DeepLinkParser <|.. DeepLinkParserImpl

    %% ===== Handlers =====
    class DeepLinkHandler~T:AppDeepLink~ {
        <<interface>>
        +supportedType: Class~T~
        +kind: DeepLinkKind
        +suspend evaluateBusinessRules(link: T): DeepLinkResult
        +navigateToDestination(link: T, navigator: AppNavigator)
    }

    class PagoTdcHandler {
        +supportedType: Class~PagoTdcDeepLink~
        +kind: DeepLinkKind
        +suspend evaluateBusinessRules(link: PagoTdcDeepLink): DeepLinkResult
        +navigateToDestination(link: PagoTdcDeepLink, navigator: AppNavigator)
    }

    class AirTimeHandler {
        +supportedType: Class~AirTimeDeepLink~
        +kind: DeepLinkKind
        +suspend evaluateBusinessRules(link: AirTimeDeepLink): DeepLinkResult
        +navigateToDestination(link: AirTimeDeepLink, navigator: AppNavigator)
    }

    class AdnHandler {
        +supportedType: Class~AdnDeepLink~
        +kind: DeepLinkKind
        +suspend evaluateBusinessRules(link: AdnDeepLink): DeepLinkResult
        +navigateToDestination(link: AdnDeepLink, navigator: AppNavigator)
    }

    DeepLinkHandler <|.. PagoTdcHandler
    DeepLinkHandler <|.. AirTimeHandler
    DeepLinkHandler <|.. AdnHandler

    %% ===== Registry =====
    class DeepLinkRegistry {
        <<interface>>
        +findHandler(link: AppDeepLink): DeepLinkHandler~AppDeepLink~?
    }

    class DeepLinkRegistryImpl {
        -handlers: List~DeepLinkHandler~AppDeepLink~~
        +findHandler(link: AppDeepLink): DeepLinkHandler~AppDeepLink~?
    }

    DeepLinkRegistry <|.. DeepLinkRegistryImpl

    DeepLinkRegistryImpl o--> DeepLinkHandler

    %% ===== Manager / Orquestador =====
    class DeepLinkManager {
        -sessionManager: SessionManager
        -store: DeepLinkStore
        -registry: DeepLinkRegistry
        -navigator: AppNavigator
        -parser: DeepLinkParser

        +handleDeepLink(uri: Uri)
        +onLoginSuccess()
        +onHomeReady()
    }

    DeepLinkManager --> SessionManager
    DeepLinkManager --> DeepLinkStore
    DeepLinkManager --> DeepLinkRegistry
    DeepLinkManager --> AppNavigator
    DeepLinkManager --> DeepLinkParser

    %% ===== AppGraph (pseudo-DI) =====
    class AppGraph {
        <<object>>
        +deepLinkManager: DeepLinkManager
        +init(app: Application)
    }

    AppGraph --> DeepLinkManager
