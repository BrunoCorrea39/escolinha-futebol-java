# Sistema de Gestão para Escolinhas de Futebol

> 🇬🇧 [Read in English](README.en.md)

Aplicação desktop em **Java 21 + Swing** para escolinhas de futebol gerenciarem alunos, turmas, chamadas, avaliações de desempenho, comunicados e mensalidades. O sistema foi construído ao longo de um semestre inteiro de Engenharia de Software: levantamento de requisitos, modelagem, desenvolvimento com padrões de projeto, testes automatizados, TDD e manutenção.

![Java](https://img.shields.io/badge/Java_21-ED8B00?logo=openjdk&logoColor=white)
![Swing](https://img.shields.io/badge/Swing-desktop-blue)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?logo=junit5&logoColor=white)
![MVC](https://img.shields.io/badge/arquitetura-MVC-lightgrey)

🎬 **[Vídeo de demonstração](https://drive.google.com/file/d/1ID43jVZuVDwP_R85njV5CMKJZdJn8X-H/view?usp=sharing)**

---

## Funcionalidades

| Perfil | O que faz |
| --- | --- |
| Administrador | Cadastra alunos, responsáveis e treinadores; gerencia planos de pagamento; acompanha faturas e inadimplência |
| Treinador | Faz a chamada da turma, registra avaliações (técnica, tática e comportamental) e publica comunicados |
| Responsável | Consulta o desempenho do aluno, o mural de avisos e o status financeiro |

Também há login por perfil, redefinição de senha, geração de faturas mensais para alunos com plano ativo e listagem de faturas vencidas.

---

## Arquitetura

O código segue **MVC** com uma camada de repositórios:

```
Codigo/src/com/escolinha/
├── domain/       # entidades: Aluno, Turma, Fatura, PlanoPagamento, Avaliacao...
├── repository/   # interfaces + implementações em memória (padrão Repository)
├── service/      # regras de negócio: AlunoService, TurmaService, FinanceiroService...
├── view/         # telas Swing (MainFrame, painéis e diálogos)
└── test/         # testes JUnit 5 (unidade e integração)
```

![Diagrama MVC](Documentacao/Diagramas/diagrama_MVC.jpg)

### Padrões de projeto

- **Repository** (minha parte): as classes de serviço dependem só de interfaces como `AlunoRepository` e `TurmaRepository`, que recebem por injeção de dependência no construtor. As implementações atuais guardam os dados em memória (`Map`/`List`), e a troca por um banco de dados não exige mexer nos serviços. Isso também facilita testar os serviços com dados controlados.
- **Observer:** o `FinanceiroService` notifica a interface quando um pagamento é registrado, sem conhecer a tela.
- **Singleton:** os repositórios em memória e o `AuthService` têm instância única, compartilhada por todas as telas e serviços.

---

## Engenharia de software aplicada

- **Requisitos:** 9 histórias de usuário com critérios de aceitação, fontes de origem e tabela de rastreabilidade, revisadas da V1 para a V2 a partir do feedback ([V1](Documentacao/DocumentoRequisitos(V1).md), [V2](Documentacao/DocumentoRequisitos(V2).md), [plano de gerenciamento](Documentacao/PlanoGerenciamentoRequisitos.md)).
- **Modelagem:** diagramas de sequência por história e protótipo de telas ([Prototipo/](Documentacao/Prototipo)).
- **Qualidade:** [plano de gerenciamento de qualidade](Documentacao/PlanoGerenciamenoQualidade.md), cenários de teste em formato Dado/Quando/Então e testes automatizados com JUnit 5 ([T3 - Testes](Documentacao/Trabalho_3/T3%20-%20Testes.md)).
- **TDD:** três funcionalidades novas escritas teste primeiro: total pago pelo aluno, faturas vencidas e geração de faturas mensais.
- **Manutenção:** correção de quatro bugs (cadastro duplicado, planos inválidos, mensagens confusas, status financeiro desatualizado) e refatorações ([T3 - Manutenção](Documentacao/Trabalho_3/T3%20-%20Manutencao.md)).

![Testes passando](Documentacao/Trabalho_3/Fotos/testes_sucesso.jpg)

---

## Como rodar

Pré-requisitos: **JDK 21** e uma IDE com suporte a JUnit 5 (o projeto foi feito no Eclipse).

1. Importe a pasta `Codigo` como projeto Java existente (`File → Import → Existing Projects into Workspace`).
2. Execute `com.escolinha.view.MainFrame` para abrir a aplicação.
3. Para os testes, rode a pasta `com.escolinha.test` como *JUnit Test*.

---

## Equipe

Trabalho em grupo da disciplina de Engenharia de Software (UTFPR Apucarana, 2025/2):

- **Bruno Correa Borges Silva** — [@BrunoCorrea39](https://github.com/BrunoCorrea39)
- **João Lucas** — [@JoaoLucasDrummond](https://github.com/JoaoLucasDrummond)
- **Guilherme Alves Silva** — [@4lvves](https://github.com/4lvves)
