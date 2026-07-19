# Miniguia de Segurança em Aplicações Web com NotebookLM

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO, com o objetivo de utilizar Inteligência Artificial como ferramenta de aprendizagem ativa.

O tema escolhido foi **Segurança em Aplicações Web**. Para organizar o estudo, foi criado um caderno temático no NotebookLM, contendo fontes selecionadas, perguntas estratégicas, comparações entre materiais, registros de dificuldades e um miniguia consolidado.

O projeto também demonstra como a engenharia de prompts pode melhorar a qualidade, a transparência e a verificabilidade das respostas geradas por Inteligência Artificial.

---

## Contexto e objetivos

Aplicações web lidam frequentemente com informações pessoais, credenciais, dados financeiros e integrações com outros sistemas. Falhas de segurança podem permitir vazamentos, alterações indevidas de dados, indisponibilidade de serviços e acesso não autorizado.

O objetivo principal deste estudo é compreender os fundamentos da segurança em aplicações web e conhecer algumas das vulnerabilidades mais relevantes para desenvolvedores iniciantes.

### Objetivos específicos

* Compreender os princípios de confidencialidade, integridade e disponibilidade;
* Identificar vulnerabilidades frequentes em aplicações web;
* Conhecer os conceitos de Security by Design e DevSecOps;
* Entender ataques como SQL Injection, XSS, IDOR, BOLA e SSRF;
* Estudar boas práticas de autenticação, autorização e controle de acesso;
* Criar prompts reutilizáveis para futuras revisões;
* Desenvolver pensamento crítico ao analisar respostas produzidas por IA.

---

## Ferramentas utilizadas

* NotebookLM;
* GitHub;
* Markdown;
* Documentos e materiais sobre OWASP;
* Inteligência Artificial para organização e revisão do conhecimento.

---

## Curadoria de fontes

As fontes abaixo foram adicionadas ao NotebookLM e utilizadas na elaboração do caderno temático.

### Fonte 1

**Título:** ANÁLISE DAS VULNERABILIDADES TOP 10 OWASP 2021

**Link:** https://ric.cps.sp.gov.br/bitstream/123456789/37465/1/analiseedesenvolvimentodesistemas_2025_1_vitorbonfadomingos_analisedasvulnerabilidadetop10owasp2021.pdf

**Contribuição para o estudo:**
Essa foi a principal fonte utilizada para compreender vulnerabilidades como quebra de controle de acesso, falhas criptográficas, injeção, design inseguro e falhas de autenticação.

### Fonte 2

**Título:** O cenário da segurança de apps e APIs em 2025 — Akamai

**Link:** https://www.akamai.com/site/pt/documents/state-of-the-internet/2025/akamai-web-application-attacks-and-api-attacks-report.pdf

**Contribuição para o estudo:**
A fonte apresentou informações sobre segurança de aplicações e APIs, casos de ataques, tendências e conceitos como BOLA e BOPLA.

### Fonte 3

**Título:** Próximos passos para DevSecOps — OWASP API Security Top 10

**Link:** https://owasp.org/API-Security/editions/2019/pt-BR/0xb1-next-devsecops

**Contribuição para o estudo:**
A fonte contribuiu principalmente para o entendimento de DevSecOps e da integração da segurança ao ciclo de desenvolvimento.

### Fonte 4

**Título:** 10 Ferramentas e Recursos com Foco em OWASP — IBSEC

**Link:** https://ibsec.com.br/10-ferramentas-e-recursos-com-foco-em-owasp

**Contribuição para o estudo:**
A fonte apresentou ambientes e recursos para prática de segurança, como OWASP Juice Shop e bWAPP.

---

## Metodologia

O estudo foi realizado nas seguintes etapas:

1. Escolha do tema;
2. Pesquisa e seleção das fontes;
3. Criação de um caderno no NotebookLM;
4. Upload das fontes;
5. Elaboração de prompts;
6. Avaliação das respostas;
7. Reformulação dos prompts;
8. Registro de dificuldades e limitações;
9. Criação do resumo estruturado;
10. Criação do glossário;
11. Criação de prompts reutilizáveis;
12. Organização do resultado neste repositório.

---

# Engenharia de prompts

## Prompt 1 — Conceitos iniciais

### Prompt utilizado

> Com base exclusivamente nas fontes adicionadas, explique o que é segurança em aplicações web, por que ela é importante e quais são os principais riscos enfrentados por aplicações web. Organize a resposta em tópicos e indique as fontes utilizadas.

### Resultado obtido

A resposta apresentou uma definição de segurança em aplicações web, explicou sua importância para a proteção de dados e descreveu riscos como:

* falhas de controle de acesso;
* injeção;
* autenticação inadequada;
* configurações incorretas;
* componentes vulneráveis;
* SSRF;
* falhas de registro e monitoramento.

### Avaliação

A resposta foi abrangente, mas apresentou muitos assuntos ao mesmo tempo. Também trouxe dados estatísticos e casos reais que precisavam ser conferidos nas fontes originais.

---

## Prompt 2 — Vulnerabilidades prioritárias

### Prompt utilizado

> Com base exclusivamente nas fontes selecionadas, apresente as cinco vulnerabilidades mais importantes para um desenvolvedor iniciante estudar. Para cada vulnerabilidade, informe definição, exemplo prático, impacto, forma de prevenção e título exato da fonte utilizada.

### Resultado obtido

O NotebookLM selecionou:

1. Quebra de Controle de Acesso;
2. Falhas Criptográficas;
3. Falhas de Injeção;
4. Design Inseguro;
5. Falhas de Identificação e Autenticação.

### Avaliação

A resposta apresentou definições, exemplos, impactos e formas de prevenção. Entretanto, todos os tópicos foram fundamentados na mesma fonte.

---

## Prompt 3 — Comparação entre fontes

### Prompt utilizado

> Utilize pelo menos três fontes diferentes disponíveis neste caderno. Compare como essas fontes explicam Quebra de Controle de Acesso, Falhas de Injeção e Falhas de Identificação e Autenticação. Para cada vulnerabilidade, apresente definição resumida, exemplo prático, principais formas de prevenção, pontos em que as fontes concordam, informações que aparecem somente em uma das fontes e título exato de cada fonte consultada. Caso alguma fonte não contenha informações suficientes, informe isso explicitamente.

### Resultado obtido

A resposta comparou três fontes e informou que uma delas não continha explicações suficientes sobre as vulnerabilidades analisadas.

O resultado apresentou:

* pontos de concordância;
* diferenças entre as fontes;
* exemplos técnicos;
* informações exclusivas;
* limitações dos materiais.

### Avaliação

Esse prompt gerou uma resposta mais transparente e verificável. A exigência de informar a insuficiência das fontes reduziu o risco de uma comparação artificial ou incompleta.

---

## Prompt 4 — Resumo estruturado

### Objetivo

Produzir um miniguia didático e progressivo sobre Segurança em Aplicações Web.

### Resultado obtido

O NotebookLM organizou o material em seções sobre:

* conceitos fundamentais;
* princípios de segurança;
* Security by Design;
* DevSecOps;
* vulnerabilidades;
* exemplos;
* formas de prevenção;
* boas práticas.

### Avaliação

O resultado foi adequado para desenvolvedores iniciantes. Algumas recomendações exigiram revisão, principalmente na diferenciação entre hash e criptografia.

---

## Prompt 5 — Glossário

### Objetivo

Criar um glossário didático com os principais termos estudados.

### Resultado obtido

Foi gerado um glossário com 18 termos, contendo definições, exemplos e referências.

### Avaliação

O conteúdo foi abrangente. Alguns termos traduzidos literalmente foram ajustados para manter a terminologia técnica mais utilizada.

---

## Prompt 6 — Prompts reutilizáveis

### Objetivo

Criar uma coleção de prompts para futuras revisões e aprofundamentos.

### Resultado obtido

O NotebookLM produziu 12 prompts organizados por categorias.

### Avaliação

Apesar de terem sido solicitados 10 prompts, o sistema produziu 12. Todos foram mantidos por serem relevantes.

---

# Cicatrizes e troubleshooting

## Cicatriz 1 — Referências pouco visíveis

Na primeira resposta, o prompt solicitava a indicação das fontes, mas os títulos não apareceram claramente no texto copiado.

### Ajuste realizado

Os prompts seguintes passaram a exigir o título exato da fonte em cada seção.

---

## Cicatriz 2 — Uso de apenas uma fonte

Mesmo com várias fontes adicionadas, o NotebookLM utilizou apenas uma fonte para responder sobre cinco vulnerabilidades.

### Ajuste realizado

O prompt foi reformulado para exigir pelo menos três fontes e comparar convergências e diferenças.

---

## Cicatriz 3 — Fonte insuficiente

Uma das fontes apenas listava vulnerabilidades, sem apresentar definições, exemplos ou formas de prevenção.

### Ajuste realizado

O prompt passou a exigir que o NotebookLM informasse explicitamente quando uma fonte não possuísse conteúdo suficiente.

---

## Cicatriz 4 — Quantidade diferente da solicitada

Foram solicitados 10 prompts reutilizáveis, mas o NotebookLM produziu 12.

### Aprendizado

Modelos de IA podem ignorar restrições quantitativas. Em tarefas com formatos rígidos, é necessário revisar e solicitar correções.

---

## Cicatriz 5 — Necessidade de revisão técnica

Algumas respostas usaram expressões que poderiam causar confusão, como tratar hash de senha como criptografia.

### Ajuste realizado

O material final diferencia funções de hash de mecanismos de criptografia reversível.

---

# Miniguia de estudo

## 1. Segurança em aplicações web

Segurança em aplicações web é o conjunto de práticas utilizadas para identificar, prevenir e mitigar vulnerabilidades em sistemas acessados por navegadores ou APIs.

Ela deve fazer parte de todo o processo de desenvolvimento, desde o planejamento até a publicação e manutenção do sistema.

---

## 2. Confidencialidade, integridade e disponibilidade

### Confidencialidade

Garante que dados privados sejam acessados somente por usuários autorizados.

### Integridade

Garante que os dados não sejam alterados ou destruídos indevidamente.

### Disponibilidade

Garante que os sistemas continuem acessíveis aos usuários legítimos.

---

## 3. Security by Design

Security by Design significa planejar os controles de segurança desde as primeiras fases do projeto.

Em vez de corrigir vulnerabilidades apenas depois que o sistema está pronto, a equipe analisa os riscos durante o desenho da arquitetura e da lógica de negócio.

---

## 4. DevSecOps

DevSecOps integra segurança, desenvolvimento e operações.

Seu objetivo é incluir verificações de segurança durante todo o ciclo de desenvolvimento, utilizando testes, análise de dependências, monitoramento e automação.

---

## 5. Quebra de Controle de Acesso

Ocorre quando um usuário consegue acessar recursos ou executar funções fora de suas permissões.

### Exemplo

Alterar o ID de um documento na URL e visualizar informações pertencentes a outro usuário.

### Prevenção

* Validar permissões no servidor;
* Aplicar o princípio do menor privilégio;
* Não confiar em identificadores enviados pelo cliente;
* Centralizar as regras de autorização;
* Testar acessos entre diferentes perfis.

---

## 6. Falhas Criptográficas

Ocorrem quando dados sensíveis são protegidos de maneira inadequada.

### Exemplo

Armazenar senhas com algoritmos fracos ou manter chaves secretas diretamente no código-fonte.

### Prevenção

* Utilizar funções adequadas para armazenamento de senhas, como Argon2 ou bcrypt;
* Utilizar salt;
* Proteger dados em trânsito com HTTPS;
* Armazenar segredos fora do código;
* Gerenciar corretamente chaves e credenciais.

---

## 7. Falhas de Injeção

Ocorrem quando entradas não confiáveis são interpretadas como comandos.

### Exemplo

Concatenar diretamente o conteúdo de um campo de formulário em uma consulta SQL.

### Prevenção

* Utilizar consultas parametrizadas;
* Validar entradas;
* Aplicar listas de valores permitidos;
* Limitar permissões do banco de dados;
* Evitar construção dinâmica insegura de comandos.

---

## 8. Design Inseguro

Design Inseguro corresponde a falhas na arquitetura ou na lógica de negócio.

### Exemplo

Um sistema de cupons que não verifica se um cupom já foi utilizado.

### Prevenção

* Realizar modelagem de ameaças;
* Analisar casos de abuso;
* Validar regras de negócio;
* Definir controles antes da implementação;
* Revisar fluxos críticos.

---

## 9. Falhas de Identificação e Autenticação

Acontecem quando o sistema não verifica adequadamente a identidade do usuário ou administra mal as sessões.

### Exemplo

Uma tela de login sem limite de tentativas, permitindo ataques automatizados.

### Prevenção

* Utilizar MFA;
* Aplicar limitação de requisições;
* Proteger sessões;
* Implementar políticas seguras de recuperação de conta;
* Monitorar tentativas suspeitas;
* Evitar credenciais padrão.

---

## 10. Boas práticas gerais

* Manter dependências atualizadas;
* Utilizar HTTPS;
* Validar dados no servidor;
* Aplicar autenticação e autorização separadamente;
* Gerenciar segredos de forma segura;
* Registrar eventos relevantes;
* Monitorar atividades suspeitas;
* Realizar testes de segurança;
* Evitar mensagens de erro detalhadas em produção;
* Aplicar o princípio do menor privilégio;
* Revisar a segurança das APIs;
* Utilizar ambientes de treinamento como OWASP Juice Shop.

---

# Glossário

| Termo                | Definição                                                      |
| -------------------- | -------------------------------------------------------------- |
| Confidencialidade    | Proteção contra acesso não autorizado a informações.           |
| Integridade          | Garantia de que dados não sejam alterados indevidamente.       |
| Disponibilidade      | Garantia de acesso aos sistemas quando necessário.             |
| Autenticação         | Processo de verificar a identidade de um usuário.              |
| Autorização          | Processo de verificar o que um usuário pode fazer.             |
| Controle de acesso   | Conjunto de regras que limita o acesso a recursos.             |
| SQL Injection        | Injeção de comandos SQL por meio de entradas inseguras.        |
| IDOR                 | Acesso indevido a objetos por manipulação de identificadores.  |
| BOLA                 | Falha de autorização em nível de objeto, comum em APIs.        |
| BOPLA                | Falha de autorização em nível de propriedade de um objeto.     |
| Hash                 | Resultado de uma função unidirecional aplicada a um dado.      |
| Salt                 | Valor aleatório adicionado antes do cálculo de hash de senha.  |
| MFA                  | Autenticação que exige dois ou mais fatores.                   |
| Security by Design   | Segurança considerada desde o planejamento do sistema.         |
| DevSecOps            | Integração de segurança ao desenvolvimento e às operações.     |
| Modelagem de ameaças | Processo de identificação antecipada de riscos.                |
| Menor privilégio     | Concessão apenas das permissões necessárias.                   |
| XSS                  | Injeção de scripts executados no navegador de outros usuários. |
| SSRF                 | Indução do servidor a realizar requisições não autorizadas.    |

---

# Prompts reutilizáveis

## Resumo e revisão

1. Com base exclusivamente nas fontes deste caderno, explique o que é o OWASP Top 10 e resuma as três vulnerabilidades mais importantes para desenvolvedores iniciantes. Indique as fontes utilizadas.

2. Crie um mapa mental em formato de tópicos sobre Segurança em Aplicações Web. Utilize apenas as fontes disponíveis e informe quando não houver dados suficientes.

## Comparação de conceitos

3. Compare ataques contra aplicações web e ataques contra APIs. Indique diferenças, semelhanças e fontes utilizadas.

4. Compare BOLA e BOPLA, destacando a diferença entre autorização em nível de objeto e autorização em nível de propriedade.

## Análise de vulnerabilidades

5. Analise a vulnerabilidade Design Inseguro, apresentando definição, exemplo, impacto e prevenção.

6. Explique as Falhas de Identificação e Autenticação e relacione-as a ataques de força bruta e credential stuffing.

## Exercícios práticos

7. Crie um exercício de identificação de SQL Injection utilizando um exemplo presente nas fontes.

8. Crie um cenário em que um desenvolvedor precise armazenar senhas e dados sensíveis. Pergunte quais práticas devem ser utilizadas.

## Simulados

9. Elabore um minissimulado com quatro perguntas sobre DevSecOps, segurança em APIs e princípio do menor privilégio. Apresente o gabarito comentado.

10. Crie três perguntas abertas baseadas em casos reais mencionados nas fontes e peça para relacioná-los a vulnerabilidades OWASP.

## Boas práticas

11. Crie um checklist de desenvolvimento seguro baseado nas fontes do caderno.

12. Crie um checklist para APIs contendo autenticação, autorização, logs, rate limiting, monitoramento e proteção de dados.

---

# Principais aprendizados

A realização deste projeto demonstrou que a Inteligência Artificial pode apoiar o processo de aprendizagem, mas suas respostas precisam ser avaliadas criticamente.

Os principais aprendizados foram:

* adicionar várias fontes não garante que todas serão utilizadas;
* prompts específicos produzem respostas mais verificáveis;
* referências precisam ser solicitadas explicitamente;
* a IA pode ignorar restrições numéricas;
* fontes podem ter níveis diferentes de profundidade;
* informações técnicas precisam ser revisadas;
* comparar fontes melhora a qualidade da aprendizagem;
* registrar erros e ajustes demonstra evolução no uso da ferramenta.

---

# Conclusão

O NotebookLM foi utilizado como ferramenta de apoio para estudar Segurança em Aplicações Web, organizar fontes e consolidar conceitos.

O projeto permitiu explorar vulnerabilidades, boas práticas, engenharia de prompts e análise crítica de respostas produzidas por Inteligência Artificial.

Mais do que obter respostas prontas, a atividade mostrou a importância de fazer boas perguntas, verificar referências e reconhecer limitações nas fontes e nos resultados gerados.

---

## Autor

Desenvolvido por **Luan Oliveira** como parte de um desafio da DIO.


