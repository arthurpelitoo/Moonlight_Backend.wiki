## Criação de Checkout

```mermaid
sequenceDiagram
    actor Cliente
    participant CC as CheckoutController
    participant CS as CheckoutService
    participant OS as OrderService
    participant OR as OrderRepository
    participant OV as order.validator
    participant PIS as PurchasedItemsService
    participant PIR as PurchasedItemsRepository
    participant MP as Mercado Pago API

    Cliente->>CC: POST /checkout (itens do carrinho)
    activate CC
    CC->>CS: createPreference(dto)
    activate CS

    loop para cada item do carrinho
        CS->>OS: canPurchaseGame(id_user, id_game)
        activate OS
        OS->>OR: canPurchaseGame(id_user, id_game)
        activate OR
        OR-->>OS: boolean
        deactivate OR
        OS-->>CS: boolean
        deactivate OS
    end

    alt usuário já possui algum item
        CS-->>CC: throw AppError (USER_ALREADY_HAVE_GAME)
        CC-->>Cliente: 400 - Já possui o jogo
    else itens liberados para compra
        CS->>MP: Preference.create(itens, back_urls, notification_url)
        activate MP
        MP-->>CS: preference_id
        deactivate MP

        CS->>OS: createOrder(dto)
        activate OS
        OS->>OV: validateOrderCreate(dto)
        activate OV
        OV-->>OS: ok
        deactivate OV
        OS->>OR: create(dto)
        activate OR
        OR-->>OS: id_order
        deactivate OR
        OS-->>CS: id_order
        deactivate OS

        CS->>PIS: createItems(id_order, itens)
        activate PIS
        loop para cada item do carrinho
            PIS->>PIR: createItem(id_order, id_game, price)
            activate PIR
            PIR-->>PIS: ok
            deactivate PIR
        end
        PIS-->>CS: ok
        deactivate PIS

        CS-->>CC: preference_id
        deactivate CS
        CC-->>Cliente: 200 - preference_id
    end
    deactivate CC
```