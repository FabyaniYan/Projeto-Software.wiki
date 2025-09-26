## Diagrama


mermaid ‘’’
 classDiagram
    class Cena {
        -numero: int
        -descricao: String
    }

    class Moradora {
        -nome: String
    }

    class Casa {
        -luzesAcesas: boolean
        -aparelhosStandBy: boolean
    }

    class Comodo {
        <<abstract>>
        -nome: String
        -luzesAcesas: boolean
    }

    class Cozinha {
        -eletrodomesticosLigados: boolean
    }

    class Quarto {
        -tipoLampada: String
    }

    class HomeOffice {
        -computadorLigado: boolean
        -carregadoresConectados: boolean
    }

    class ODS7 {
        -descricao: String
    }

    Cena "1" -- "1..*" Moradora : Envolve
    Casa "1" -- "1..*" Comodo : Contém
    Comodo <|-- Cozinha
    Comodo <|-- Quarto
    Comodo <|-- HomeOffice
    Moradora "1..*" -- "1" Casa : Habita
    Cena "1" -- "1" ODS7 : Referencia
```