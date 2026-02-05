```mermaid
flowchart TD
    start((Início)) --> firstInput[\Digite o primeiro número\] --> secondInput[\Digite o segundo número\] --> thirdInput[\Digite o terceiro número\] --> firstCalc[N1 + N2 + modulo de N1 - N2] --> secondCalc[Resultado anterior / 2 = RP 'Resultado parcial']
    secondCalc --> thirdCalc[RP + N3 + modulo de RP - N3] --> fourthCalc[Resultado anterior / 2 = Resultado final] --> verification{Resultado final = N1?}
    verification --> |Sim| firstResult[/Primeiro número é o maior/]
    verification --> |Não| lastVerification{Resultado final = N2?}
    lastVerification --> |Sim| secondResult[/Segundo número é o maior/]
    lastVerification --> |Não| thirdResult[/Terceiro número é o maior/]

    firstResult --> final([Fim])
    secondResult --> final
    thirdResult --> final
```