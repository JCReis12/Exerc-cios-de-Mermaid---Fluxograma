```mermaid
flowchart TD
    start((Início)) --> input[\Digite um número\]
    input --> firstVerification{N < 2?} 
    firstVerification --> |Sim| A[/Seu número NÃO é primo/] --> final([Fim])

    firstVerification --> |Não| secondVerification{N = 2?} 
    secondVerification --> |Sim| B[/Seu número É primo/] --> final
    secondVerification --> |Não| variableDef[Definir contador 'i' com valor inicial = 2] --> thirdVerification{N % i = 0?}
    thirdVerification --> |Não| variableAdd[i + 1] --> thirdVerification
    thirdVerification --> |Sim| lastVerification{i = N?} --> |Sim| B
    lastVerification --> |Não| A





    


```