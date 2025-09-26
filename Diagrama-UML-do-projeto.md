## Diagrama de classes

````mermaid
classDiagram
    class Cena {
        numero: int
        descricao: String
    }

    class Moradora {
        nome: String
    }

    class Casa {
        luzesAcesas: boolean
        aparelhosStandBy: boolean
    }

    class Comodo {
        <<abstract>>
        nome: String
        luzesAcesas: boolean
    }

    class Cozinha {
        eletrodomesticosLigados: boolean
    }

    class Quarto {
        tipoLampada: String
    }

    class HomeOffice {
        computadorLigado: boolean
        carregadoresConectados: boolean
    }

    class ODS7 {
        descricao: String
    }

    class Camera {
        posicao: String
    }

    class MarcadorPosicao {
        id: String
    }

    class DispositivoEletrico {
        <<abstract>>
        estado: boolean
    }

    class Televisao {
        canal: String
    }

    class Microondas {
        tempo: int
    }

    class Computador {
        ligado: boolean
    }

    class Lampada {
        tipo: String
    }

    %% Heranças
    Comodo <|-- Cozinha
    Comodo <|-- Quarto
    Comodo <|-- HomeOffice

    DispositivoEletrico <|-- Televisao
    DispositivoEletrico <|-- Microondas
    DispositivoEletrico <|-- Computador
    DispositivoEletrico <|-- Lampada

    %% Relações principais
    Cena "1" -- "1..*" Moradora : envolve
    Moradora "1..*" -- "1" Casa : habita
    Casa "1" -- "1..*" Comodo : contém
    Cena "1" -- "1" ODS7 : referencia


````
