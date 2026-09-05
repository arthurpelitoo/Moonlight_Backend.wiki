## Caso de Uso do Admin

```plantuml
@startuml UC_Admin_Estudio
left to right direction
actor Administrador

rectangle "Moonlight - Casos de Uso Administrativo" {
  usecase "Atribuir Cargo a Usuário" as UC20
  usecase "Suspender/Banir Usuário" as UC21
  usecase "Gerenciar Categoria" as UC22
  usecase "Gerenciar Promoção" as UC23
  usecase "Aprovar/Rejeitar Jogo" as UC24
  usecase "Aprovar/Rejeitar Reembolso" as UC25
  usecase "Criar/Editar Jogo" as UC26
  usecase "Fazer Upload de Mídia" as UC27

  Administrador --> UC20
  Administrador --> UC21
  Administrador --> UC22
  Administrador --> UC23
  Administrador --> UC24
  Administrador --> UC25
  Administrador --> UC26

  UC27 ..> UC26 : <<extend>>
}
@enduml
```

## Caso de Uso do Cliente

```plantuml
@startuml UC_Cliente
left to right direction
actor Cliente

rectangle "Moonlight - Casos de Uso do Cliente" {
  usecase "Cadastrar-se" as UC01
  usecase "Autenticar-se" as UC02
  usecase "Navegar/Buscar Jogos" as UC03
  usecase "Ver Detalhes do Jogo" as UC04
  usecase "Gerenciar Wishlist" as UC05
  usecase "Finalizar Compra" as UC06
  usecase "Consultar Pedidos/Biblioteca" as UC07
  usecase "Avaliar Jogo" as UC08
  usecase "Solicitar Reembolso" as UC09
  usecase "Solicitar Exclusão da Conta" as UC10

  Cliente --> UC01
  Cliente --> UC02
  Cliente --> UC03
  Cliente --> UC05
  Cliente --> UC06
  Cliente --> UC07
  Cliente --> UC08
  Cliente --> UC09
  Cliente --> UC10

  UC04 ..> UC03 : <<extend>>
  UC05 ..> UC02 : <<include>>
  UC06 ..> UC02 : <<include>>
  UC07 ..> UC02 : <<include>>
  UC08 ..> UC02 : <<include>>
  UC09 ..> UC02 : <<include>>
  UC10 ..> UC02 : <<include>>
}
@enduml

```
## Caso de Uso do Estudio

```plantuml
@startuml UC_Estudio
left to right direction
actor "Estúdio Parceiro" as Estudio

rectangle "Moonlight - Casos de Uso Estudio" {
  usecase "Associar categorias existentes aos Proprios Jogos" as UC32
  usecase "Gerenciar Promoção dos Proprios Jogos" as UC33
  usecase "Criar/Editar Jogo (Rascunho)" as UC34
  usecase "Enviar Jogo para Revisão" as UC35
  usecase "Fazer Upload de Mídia" as UC36

  Estudio --> UC32
  Estudio --> UC33
  Estudio --> UC34

  UC36 ..> UC34 : <<extend>>
  UC35 ..> UC34 : <<extend>>
}
@enduml
```