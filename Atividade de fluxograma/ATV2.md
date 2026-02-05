```mermaid

flowchart TD
    start((Início)) --> input[\Qual a sua nota?\]
    input --> verification{Nota >= 50?}
    verification --> |Não| A[/Reprovado/]
    A --> final([Fim])
    verification --> |Sim| secondInput[\Qual sua frequência\] --> secondVerification{Frequência >= 75%} 

    secondVerification --> |Sim| B[/Aprovado/]
    secondVerification --> |Não| A
    B --> final

```