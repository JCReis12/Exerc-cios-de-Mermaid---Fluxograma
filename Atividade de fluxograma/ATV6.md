```mermaid
flowchart TD
    start((Início)) --> firstInput[\Digite o primeiro número\] --> secondInput[\Digite o segundo número\] --> calculation[N1 + N2 + modulo de N1 - N2] --> secondCalculation[Resuldado anterior / 2 = Resultado final] --> verification{Resultado final = N1?}
    verification --> |Sim| firstResult[/Primeiro número é o maior/] --> final([Fim])
    verification --> |Não| secondResult[/Segundo número é o maior/] --> final


```