```mermaid
flowchart TD
    start((Início)) --> input[\Digite um número\]
    input --> calc[Multiplicação do N com seu antecessor, assim continnuamente, até que o antecessor seja = 0, então pare] 
    calc --> result[/Resultado/]
    result --> final([Fim])
```