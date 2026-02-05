```mermaid
flowchart TD
    start((Início)) --> input[\Digite um número\]--> verification{Resto da divisão do número por 2 = 0?}
    verification --> |Sim| A[/Número Par/]
    verification --> |Não| B[/Número Impar/]
    A --> final([Fim])
    B --> final
```