# Entregable 2

Esta página documenta Sync en el commit [`6faa00c`](https://github.com/SailBliss/Entrega-1_ARQSW/commit/6faa00c1b8a50ed71645f7924fecfd8cb396bc19). El [Entregable 1](Entregable) contiene el modelo verbal y los diagramas originales de [clases](https://github.com/user-attachments/assets/cb2ed156-9576-45e8-8cef-bab59b1fe091) y [arquitectura MVC](https://github.com/user-attachments/assets/1e9b2e90-3936-45e8-b2e0-9dc31f8807d2).

## Diagrama de clases

Las líneas continuas muestran asociaciones Eloquent y sus multiplicidades. Las flechas punteadas muestran dependencias. El triángulo hueco identifica herencia en línea continua y realización de una interfaz en línea punteada. Se muestran los atributos y métodos relevantes para el alcance de la entrega.

```mermaid
classDiagram
    direction LR

    namespace Dominio {
        class User {
            +bigint id
            +string name
            +string email
            +bool is_admin
        }
        class Watch {
            +bigint id
            +string name
            +string brand
            +text description
            +int price
            +int stock
            +string image
        }
        class CartItem {
            +int quantity
            +subtotal() int
        }
        class WishlistItem
        class Order {
            +int total
            +bigint gift_plant_id
            +string gift_plant_name
        }
        class OrderItem {
            +int quantity
            +int price
        }
        class WatchCertificate {
            +string serial_number
            +string certificate_hash
            +string block_hash
            +string status
        }
    }

    namespace Controladores {
        class Controller {
            <<abstract>>
        }
        class CartController {
            +index(request, plantService)
            +checkout(request, plantService)
        }
        class CertificateVerificationController {
            +show(hash, blockchainService)
        }
        class PreferenceController {
            +update(request, preference)
        }
    }

    namespace Servicios {
        class BlockchainService {
            +issueAndMine(order, item) WatchCertificate
            +verifyOnNode(certificateHash, nodeUrl) array
            +verifyConsensusAcrossNodes(certificateHash, nodes) array
        }
        class PlantService {
            +getAvailablePlants() array
            +getRandomGiftPlant()
            +notifyStockReduction(plantId) bool
        }
    }

    namespace Divisas {
        class PriceFormatter {
            +format(cop, quantity) string
            +formatCop(cop) string
        }
        class ExchangeRateProviderInterface {
            <<interface>>
            +copToUsd() ExchangeRate?
        }
        class ApiExchangeRateProvider
        class ManualExchangeRateProvider
        class ExchangeRate
        class ExchangeRateServiceProvider {
            +register() void
        }
    }

    User "1" -- "0..*" Order : orders / user
    User "1" -- "0..*" CartItem : cartItems / user
    User "1" -- "0..*" WishlistItem : wishlistItems / user
    Watch "1" -- "0..*" CartItem : cartItems / watch
    Watch "1" -- "0..*" WishlistItem : wishlistItems / watch
    Watch "1" -- "0..*" OrderItem : orderItems / watch
    Order "1" -- "0..*" OrderItem : items / order
    User "1" -- "0..*" WatchCertificate : certificates / user
    Watch "1" -- "0..*" WatchCertificate : certificates / watch
    Order "1" -- "0..*" WatchCertificate : certificates / order
    OrderItem "1" -- "0..1" WatchCertificate : certificate / orderItem

    Controller <|-- CartController
    Controller <|-- CertificateVerificationController
    Controller <|-- PreferenceController
    CartController ..> Order : crea
    CartController ..> PlantService : solicita obsequio
    CartController ..> BlockchainService : emite
    CertificateVerificationController ..> BlockchainService : verifica
    CertificateVerificationController ..> WatchCertificate : consulta
    BlockchainService ..> WatchCertificate : registra

    PriceFormatter ..> ExchangeRateProviderInterface : usa
    ExchangeRateProviderInterface ..> ExchangeRate : retorna si disponible
    ExchangeRateProviderInterface <|.. ApiExchangeRateProvider
    ExchangeRateProviderInterface <|.. ManualExchangeRateProvider
    ExchangeRateServiceProvider ..> ExchangeRateProviderInterface : registra el enlace
    ExchangeRateServiceProvider ..> ApiExchangeRateProvider : driver api
    ExchangeRateServiceProvider ..> ManualExchangeRateProvider : driver manual
```

`OrderItem::certificate()` expone un `HasOne` y el checkout emite un certificado por línea. La migración define una clave foránea a `order_items` y unicidad para `serial_number` y `certificate_hash`. La cardinalidad `0..1` representa el modelo Eloquent, pues `order_item_id` carece de restricción de unicidad en la base. El obsequio se guarda como atributos del pedido. [OrderItem](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Models/OrderItem.php) · [Migración de certificados](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/database/migrations/2026_10_28_000000_create_watch_certificates_table.php) · [Migración del obsequio](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/database/migrations/2026_11_10_000000_add_gift_plant_to_orders_table.php)

## Diagrama de arquitectura

Las flechas indican quién inicia cada comunicación. Las respuestas HTML o JSON se devuelven por la misma conexión. El límite de Docker Compose representa la configuración versionada. Las conexiones entre el nodo principal y los otros dos combinan difusión de bloques y consulta de cadenas entre pares.

```mermaid
flowchart TB
    browser["Navegador<br/>Visitante, cliente y administrador"]
    rates["ExchangeRate-API"]
    plants["API del equipo de plantas"]

    subgraph compose["Despliegue definido en Docker Compose"]
        subgraph laravel["Sync · Laravel 12 · app"]
            web["routes/web.php<br/>Rutas públicas, auth y admin · SetLocale"]
            controllers["Controladores MVC<br/>Catálogo, cuenta, carrito, admin y certificados"]
            blade["Vistas Blade<br/>Tienda y administración"]
            eloquent["Modelos Eloquent"]
            prefs["PreferenceController<br/>Cookies locale y currency"]
            lang["resources/lang · ES/EN"]
            price["PriceFormatter"]
            binding["ExchangeRateServiceProvider<br/>config/exchange.php"]
            contract["ExchangeRateProviderInterface"]
            api["ApiExchangeRateProvider"]
            manual["ManualExchangeRateProvider<br/>Modo de demostración"]
            gift["PlantService"]
            blockchain["BlockchainService"]

            web --> controllers
            web --> prefs
            controllers --> blade
            blade -->|Traduce según idioma| lang
            blade --> price
            controllers --> eloquent
            controllers --> gift
            controllers --> blockchain
            blockchain -->|Registra certificados| eloquent
            price --> contract
            binding -.->|Enlace en el contenedor| contract
            contract -->|api| api
            contract -->|manual| manual
        end

        db[("db · MySQL 8.4")]

        subgraph peers["blockchain_net · Nodos Flask"]
            store["node_store · 5001<br/>Emisión y minado"]
            auditor["node_auditor · 5002"]
            notary["node_notary · 5003"]
            store <-->|HTTP JSON · sincronización| auditor
            store <-->|HTTP JSON · sincronización| notary
            auditor <-->|HTTP JSON · consulta de cadena| notary
        end

        eloquent -->|SQL · TCP 3306| db
        blockchain -->|HTTP JSON · emisión y verificación| store
        blockchain -->|HTTP JSON · verificación| auditor
        blockchain -->|HTTP JSON · verificación| notary
    end

    browser -->|HTTP · HTML y formularios| web
    api -->|HTTPS JSON · GET /v6/latest/COP| rates
    gift -->|HTTP JSON · GET /api/plantas-disponibles| plants
    classDef external fill:#e8f2ff,stroke:#4377aa,color:#172f4a
    class rates,plants external
```

[Composición Laravel y MySQL](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/docker-compose.laravel.yml) · [Composición de nodos](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/docker-compose.blockchain.yml) · [Rutas web](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/routes/web.php)

## Conversión de moneda e inversión de dependencias

Blade usa `PriceFormatter` para presentar precios. La cookie `currency` habilita la vista en USD. Los precios, importes de las líneas y totales de pedido se guardan en COP. Cuando se solicita USD, el formateador multiplica el importe en COP por la tasa y redondea el resultado visual a dos decimales. Reutiliza la tasa o su ausencia durante la misma petición. Si no hay una tasa utilizable, la vista muestra COP y puede informar la indisponibilidad. [PriceFormatter](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Services/PriceFormatter.php)

El contrato `ExchangeRateProviderInterface::copToUsd(): ?ExchangeRate` permite intercambiar proveedores. Laravel carga `ExchangeRateServiceProvider` desde `bootstrap/providers.php`. El servicio registra el contrato en el contenedor y selecciona el proveedor según `exchange.driver`, configurable con `EXCHANGE_RATE_DRIVER`. [Contrato](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Contracts/ExchangeRateProviderInterface.php) · [Registro](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/bootstrap/providers.php) · [Enlace](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Providers/ExchangeRateServiceProvider.php) · [Configuración](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/config/exchange.php)

- **`ApiExchangeRateProvider`**. Es el proveedor predeterminado. Consulta `GET https://open.er-api.com/v6/latest/COP` con aceptación JSON, dos segundos de conexión y tres segundos de espera total. Comprueba el éxito HTTP y del proveedor, la base COP, la tasa numérica USD y las marcas de vigencia.
- **Caché y errores**. La clave `exchange:cop-usd:v1` guarda una tasa válida hasta la siguiente actualización indicada por la API, con un máximo de 24 horas. Ante una ausencia, el proveedor toma un bloqueo con vigencia de 10 segundos y espera hasta cuatro segundos para adquirirlo. Las respuestas fallidas se guardan como indisponibles durante 60 segundos y los HTTP 429 durante 20 minutos. Un fallo de conexión, una tasa inválida o la espera agotada del bloqueo pueden dejar al formateador sin tasa. [Proveedor API](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Services/Exchange/ApiExchangeRateProvider.php)
- **`ManualExchangeRateProvider`**. Usa `EXCHANGE_RATE_MANUAL_COP_USD`, marca la tasa como de demostración y devuelve `null` en producción o si el valor es inválido. Se activa mediante el driver `manual`. [Proveedor manual](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Services/Exchange/ManualExchangeRateProvider.php)

## Internacionalización

El selector Blade envía `POST /preferences/locale` con `es` o `en`. El selector de moneda usa `POST /preferences/currency` con `COP` o `USD`. `PreferenceController::update()` valida el valor, redirige a la página anterior y emite la cookie correspondiente con duración de 525 600 minutos. `SetLocale` lee la cookie en las peticiones web y aplica español si la preferencia falta o es inválida. `AppServiceProvider` registra `resources/lang` como directorio de traducción. [Selector](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/resources/views/partials/preferences.blade.php) · [Preferencias](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/PreferenceController.php) · [Middleware](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Middleware/SetLocale.php) · [Recursos de traducción](https://github.com/SailBliss/Entrega-1_ARQSW/tree/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/resources/lang)

## Blockchain y certificados

1. `CartController::checkout()` confirma el pedido en MySQL. Luego llama a `BlockchainService::issueAndMine()` para cada línea de pedido.
2. El servicio calcula el SHA-256 del JSON con claves ordenadas, crea un `WatchCertificate` con estado `pending` y envía al nodo principal un subconjunto de los datos del certificado. Usa HTTP con token de emisor para `POST /transactions/new` y `POST /mine`. Si recibe el bloque, registra su índice y hash y cambia el estado a `mined`. Un fallo de comunicación puede dejar el certificado en `pending` con el pedido ya confirmado.
3. `node_store` mina y difunde el bloque a los pares mediante `POST /blocks/receive`. Los nodos pueden consultar las cadenas de los pares mediante `GET /internal/chain`. Esas llamadas usan el token entre pares. Cada nodo guarda su cadena y sus transacciones pendientes en `/data/state.json`, respaldado por su propio volumen.
4. `GET /certificates/{hash}` devuelve una vista Blade. `CertificateVerificationController::show()` combina el registro local con `GET /verify/{hash}` de cada nodo. El cálculo de Laravel requiere que todos los nodos configurados verifiquen y que se observe un único hash de bloque distinto. La API Flask expone datos públicos de verificación mediante una proyección del registro.

[Checkout](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/CartController.php#L83) · [Servicio blockchain](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Services/BlockchainService.php) · [Controlador de verificación](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Http/Controllers/CertificateVerificationController.php) · [Nodo Flask](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/blockchain_network/node.py)

## Integraciones entre equipos

**Consumo del catálogo de plantas.** `CartController` usa `PlantService::getAvailablePlants()` a través de `getRandomGiftPlant()`. El servicio consulta por HTTP el endpoint configurable `PLANTS_API_URL`, cuya ruta predeterminada es `/api/plantas-disponibles`. Lee `data` del JSON, filtra existencias positivas y usa una caché de cinco minutos por defecto. Al reunir dos relojes, el carrito puede seleccionar una planta y conservarla en sesión. El checkout registra los datos del obsequio en `Order`. Si la consulta falla o no hay existencias, la tienda puede continuar sin obsequio. El código intenta `POST /api/plantas/{id}/reducir-stock` durante el checkout. La disponibilidad de esa operación en la API aliada está pendiente de confirmación. [PlantService](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/app/Services/PlantService.php) · [Configuración](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/config/plants.php)

**Servicio provisto y aplicación consumidora.** La rúbrica registra que el servicio provisto fue aceptado en la evaluación. En el commit revisado, Laravel ofrece la vista web de certificados y los nodos blockchain ofrecen endpoints JSON. El endpoint REST de catálogo de relojes y la aplicación externa que realiza el consumo están pendientes de evidencia en código. Para incorporar ese flujo al diagrama se requiere identificar la ruta, el contrato JSON y el punto de llamada de la aplicación consumidora. [Rutas de Laravel](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/routes/web.php) · [Rutas del nodo](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/blockchain_network/node.py)

## Despliegue y pruebas

Los archivos Compose definen Laravel, MySQL y tres nodos blockchain. Los nodos y MySQL tienen volúmenes persistentes. La guía del repositorio describe el despliegue en una VM de Compute Engine. La instancia activa y las llamadas entre equipos requieren verificación en el entorno desplegado. [Guía de despliegue](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/docker/DEPLOYMENT.md)

`PriceFormatterTest` contiene dos pruebas unitarias sobre precisión en COP y redondeo en USD. El repositorio también contiene pruebas funcionales de preferencias, tasa de cambio, obsequio y certificados. La revisión de la Wiki verificó la correspondencia con el código y el renderizado local de los diagramas. La ejecución de las pruebas de aplicación queda fuera de esta verificación documental. [Pruebas unitarias](https://github.com/SailBliss/Entrega-1_ARQSW/blob/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/tests/Unit/PriceFormatterTest.php) · [Pruebas funcionales](https://github.com/SailBliss/Entrega-1_ARQSW/tree/6faa00c1b8a50ed71645f7924fecfd8cb396bc19/tests/Feature)
