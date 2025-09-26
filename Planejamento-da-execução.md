***

## Planejamento do desenvolvimento do Projeto (Divisão de tarefas e cronograma)
   O projeto teve início com a definição do tema central, que foi a economia de energia residencial, alinhada à ODS 7 – Energia Acessível e Limpa. A escolha desse tema se deu pela relevância no cotidiano das pessoas e pelo impacto positivo que pequenas atitudes podem gerar na redução do consumo de energia elétrica. Depois pensamos em quais situações do dia a dia poderiam ser representadas de forma clara na animação, como apagar luzes, desligar aparelhos em stand-by, trocar lâmpadas por LED e passar a mensagem da nossa ODS escolhida.

   Em seguida, foi elaborado um storyboard para organizar a narrativa, nele foram definidas as cenas, os diálogos dos personagens e a ordem cronológica das ações, o que ajudou a visualizar o resultado antes mesmo da animação ser criada.
Com o storyboard pronto, passamos para a etapa de implementação no Alice. Nessa fase, criamos os cenários correspondentes aos cômodos da casa (sala, cozinha e quarto), inserimos os personagens Faby e Rute e adicionamos os objetos que fariam parte da interação, como lâmpadas, televisão, micro-ondas e computador. Também programamos os movimentos, falas e transições, respeitando a sequência planejada no storyboard.

Para a implementação, o grupo estruturou um cronograma simples em três etapas principais:

* Criação das cenas: montagem dos ambientes (sala, cozinha e quarto), inserção dos personagens Faby e Rute, posicionamento das câmeras e objetos interativos.
* Programação e testes: criação dos métodos de fala, movimentos e transições, com verificação do tempo de execução e ajustes de sincronização entre falas e ações.
* Ajustes finais: refinamento das falas, correção de pequenos erros e testes completos para garantir o funcionamento contínuo da animação.
***



## Aplicação dos Conceitos de Orientação a Objetos

Durante a implementação da animação, todos os conceitos de Orientação a Objetos solicitados foram incorporados de forma consciente para atender aos requisitos da disciplina e da ODS 7 – Energia Limpa e Acessível.

---

#### **Complexidade**

O projeto lida com **diversos cenários, personagens, câmeras e objetos interativos**.
Por exemplo, no método `myFirstMethod` é feito o encadeamento das chamadas `cenaSala → cenaCozinha → cenaQuarto → cenaFinal`, intercalando **delays**, movimentos de personagens, falas e mudanças de câmera.
Essa quantidade de elementos (televisão, micro-ondas, lâmpadas, computador, geladeira, etc.) exige controlar tempo, opacidade, cores e posições, representando um problema de programação com **múltiplas ações simultâneas e dependentes**.

---

#### **Abstração**

Cada cômodo da casa foi representado por um **procedimento independente** que oculta detalhes internos:

* `cenaSala`, `cenaCozinha`, `cenaQuarto` e `cenaFinal` contêm apenas a lógica daquela cena – diálogos, movimentos e chamadas para desligar aparelhos – sem expor como a TV ou as lâmpadas realmente mudam de cor ou opacidade.
  Assim, quem chama `cenaCozinha` não precisa saber que o micro-ondas é desligado pelo método `desligarMicroondas`.

---

#### **Encapsulamento**

As ações repetitivas foram **encapsuladas** em métodos que escondem a implementação:

* `desligarTV` altera **opacidade** e **cor** de `this.tv1`, `this.tv2` e `this.television` para simular desligamento.
* `desligarLamps` recebe os objetos de lâmpada e o quanto as persongens devem se aproximar, para ajusta a opacidade em bloco.
  Quem usa esses métodos só precisa chamá-los, sem conhecer os detalhes de setagem de cor ou valores numéricos.

---

#### **Modularização**

O código foi dividido em **módulos**:

* Cada cômodo tem um procedimento próprio (`cenaSala`, `cenaCozinha`, `cenaQuarto`, `cenaFinal`).
* Cada ação tem seu método (por exemplo, `falaSala`, `falaCozinha`, `falaQuarto` centralizam as falas e alguns movimentos que ocorrem enquanto elas estão acontecendo).
  Isso facilitou testes individuais, permitindo executar apenas uma cena ou fala para depuração.

---

#### **Hierarquia e Herança**

As personagens **Rute** e **Faby** foram criadas a partir da hierarquia do Alice:

* Ambas derivam da classe `Person` → `AdultPerson` (Faby) e `TeenPerson` (Rute).
  Graças a essa **herança**, métodos genéricos como `moveTo`, `say`, `turnToFace` puderam ser usados nos dois personagens sem reescrever comportamentos básicos.

---

#### **Typing (Tipos)**

Alguns métodos usam **parâmetros tipados**, garantindo que apenas objetos corretos sejam aceitos:

* O procedimento `desligarLamps` foi declarado com parâmetros `Lamp lampA`, `Lamp lampB` e `DecimalNumber close`.
  Ao chamar, como em `desligarLamps(this.lamp1, this.lamp2, -0.8)`, o Alice verifica que realmente são **Lamps** e um número decimal, evitando erros de execução.

---

#### **Polimorfismo**

O método `desligarLamps` é aplicado a diferentes lâmpadas em cenas diferentes:

* Na sala: `desligarLamps(this.lamp1, this.lamp2, -0.8)`
* No quarto: `desligarLamps(this.lamp4, this.lamp3, -0.25)`
  A **mesma assinatura** é usada para objetos diferentes, demonstrando polimorfismo em ação.

---

#### **Concorrência**

O recurso **“do together”** foi usado em vários métodos para permitir ações simultâneas:

* Em `cenaSala`, enquanto a câmera move para `cameraSala`, as personagens andam e viram para as marcas de cena **ao mesmo tempo**.
* Em `desligarLamps`, as duas lâmpadas têm sua opacidade alterada simultaneamente.
  Isso dá mais realismo e **sincroniza os eventos**.

---

#### **Persistência de Estado do Objeto**

As alterações feitas em cada objeto permanecem ao longo da execução:

* Quando a opacidade de `this.tv` é definida como 0 em `desligarTV`, a televisão permanece “desligada” nas próximas chamadas de cena.
* O mesmo ocorre com as lâmpadas, que continuam apagadas mesmo após a troca de câmera ou a execução de outros métodos, evidenciando a **manutenção do estado**.