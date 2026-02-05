```mermaid
flowchart TD
    start((Início)) --> input[\Qual a sua idade?\]
    input --> verification{Idade < 16?}
    verification --> |Sim| A[/Você não pode votar/]
    verification --> |Não| secondVerification{Idade >= 18} --> |Não| B[/Você pode votar, porém não obrigatoriamente/]
    secondVerification --> |Sim| C[/Você deve votar/]
    A --> final([Fim])
    B --> final
    C --> final







```