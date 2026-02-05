```mermaid
flowchart TD
    start(( Início))-->input[\Qual a sua nota?\]
    input-->verification{Nota >= 50?}
    verification --> |Sim| A[/Aprovado/]
    verification --> |Não| B[/Reprovado/]
    A --> final([Fim])
    B --> final

```