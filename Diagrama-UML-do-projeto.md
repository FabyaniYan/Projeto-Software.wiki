## Diagrama

````mermaid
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

    %% Novas classes relevantes
    class Camera
    class MarcadorPosicao

    class DispositivoEletrico {
        <<abstract>>
        -estado: boolean
    }

    class Televisao
    class Microondas
    class Computador
    class Lampada

    DispositivoEletrico <|-- Televisao
    DispositivoEletrico <|-- Microondas
    DispositivoEletrico <|-- Computador
    DispositivoEletrico <|-- Lampada

    %% Relações existentes
    Cena "1" -- "1..*" Moradora : Envolve
    Casa "1" -- "1..*" Comodo : Contém
    Comodo <|-- Cozinha
    Comodo <|-- Quarto
    Comodo <|-- HomeOffice
    Moradora "1..*" -- "1" Casa : Habita
    Cena "1" -- "1" ODS7 : Referencia

    %% Novas relações
    Casa *-- Camera
    Casa *-- MarcadorPosicao
    Comodo *-- DispositivoEletrico
    Moradora ..> DispositivoEletrico : Interage

````
