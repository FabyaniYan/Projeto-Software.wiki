***
## Diagrama de classes do Projeto

````mermaid
classDiagram
    class Cena {
        numero: int
        descricao: String
    }

    class Pessoa {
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

    class Sala {
        televisaoPresente: boolean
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
    Comodo <|-- Sala
    Comodo <|-- Cozinha
    Comodo <|-- Quarto
    Comodo <|-- HomeOffice

    DispositivoEletrico <|-- Televisao
    DispositivoEletrico <|-- Microondas
    DispositivoEletrico <|-- Computador
    DispositivoEletrico <|-- Lampada

    %% Relações principais
    Cena "1" -- "1..*" Pessoa : envolve
    Pessoa "1..*" -- "1" Casa : habita
    Casa "1" -- "1..*" Comodo : contém
    Cena "1" -- "1" ODS7 : referencia
    Pessoa ..> DispositivoEletrico : interage




````


***



**Abstração:** `DispositivoEletrico` representa a ideia geral de aparelhos; `Lampada` é uma realização concreta.

**Modularização:** métodos de `Computador` isolam ações (ligar/desligar) em módulos independentes.

**Encapsulamento:** atributos como `canal` em `Televisao` ou `tempo` em `Microondas` só são alterados por métodos.

**Hierarquia/Herança:** `Comodo` é a classe-pai de `Sala`, `Cozinha`, `Quarto` e `HomeOffice`, que herdam seus atributos.

**Typing (Tipos):** parâmetros dos métodos aceitam apenas objetos do tipo correto, como `Lamp` em `desligarLamps`.

**Polimorfismo:** o mesmo método `desligarLamps` atua em diferentes lâmpadas (sala ou quarto).

**Concorrência:** métodos de `Cena` usam *do together* para falas e desligamentos simultâneos.

**Persistência de Estado:** o atributo `estado` em `DispositivoEletrico` mantém o objeto ligado ou desligado entre as cenas.

