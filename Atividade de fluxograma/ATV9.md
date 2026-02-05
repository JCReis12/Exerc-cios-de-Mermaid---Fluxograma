```mermaid
flowchart TD
    start([Início]) --> input[\Digite um número\]
    input --> verification{Número % 2 = 0?}
    verification --> |Sim| A[/Seu número é par/]
    verification --> |Não| B[/Seu número é impar/]
    A --> final([Fim])
    B --> final
```