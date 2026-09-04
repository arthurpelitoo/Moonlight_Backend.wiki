## Criação de Checkout

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant CC@{ "type": "control", "alias": "CheckoutController" }
    participant CS@{ "type": "control", "alias": "CheckoutService" }
    participant OS@{ "type": "control", "alias": "OrderService" }
    participant OR@{ "type": "database", "alias": "OrderRepository" }
    participant OV@{ "type": "boundary", "alias": "order.validator" }
    participant PIS@{ "type": "control", "alias": "PurchasedItemsService" }
    participant PIR@{ "type": "database", "alias": "PurchasedItemsRepository" }
    participant MP@{ "type": "boundary", "alias": "Mercado Pago API" }

    Cliente->>+CC: POST /checkout (itens do carrinho)
    CC->>+CS: createPreference(dto)

    loop para cada item do carrinho
        CS->>+OS: canPurchaseGame(id_user, id_game)
        OS->>+OR: canPurchaseGame(id_user, id_game)
        OR-->>-OS: boolean
        OS-->>-CS: boolean
    end

    alt usuário já possui algum item
        CS-->>CC: throw AppError (USER_ALREADY_HAVE_GAME)
        CC-->>Cliente: 400 - Já possui o jogo
    else itens liberados para compra
        CS->>+MP: Preference.create(itens, back_urls, notification_url)
        MP-->>-CS: preference_id

        CS->>+OS: createOrder(dto)
        OS->>+OV: validateOrderCreate(dto)
        OV-->>-OS: ok
        OS->>+OR: create(dto)
        OR-->>-OS: id_order
        OS-->>-CS: id_order

        CS->>+PIS: createItems(id_order, itens)
        loop para cada item do carrinho
            PIS->>+PIR: createItem(id_order, id_game, price)
            PIR-->>-PIS: ok
        end
        PIS-->>-CS: ok

        CS-->>-CC: preference_id
        CC-->>-Cliente: 200 - preference_id
    end
```