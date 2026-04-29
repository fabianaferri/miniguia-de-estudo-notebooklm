# Miniguia de Estudos com IA: Quality Engineering e Testes de APIs usando NotebookLM

## Sobre o Projeto
Este projeto explora o uso do NotebookLM como ferramenta de aprendizagem ativa para estudar fundamentos de Quality Engineering e testes de APIs.
A proposta foi utilizar Inteligência Artificial não apenas para obter respostas, mas como apoio na construção de conhecimento, experimentação de prompts e consolidação de referências.
Este repositório documenta o processo completo: curadoria de fontes, engenharia de prompts, dificuldades encontradas e o miniguia final gerado.

---

## Objetivos
- Compreender fundamentos de Quality Engineering
- Revisar boas práticas em testes de APIs
- Explorar como IA pode apoiar aprendizado técnico
- Criar prompts reutilizáveis para futuras revisões
- Consolidar conhecimento em formato estruturado

---

## Fontes Utilizadas no NotebookLM
Foram utilizadas 5 fontes abertas em PDF e artigos técnicos:

### 1. API Testing Best Practices
Fonte:
https://swagger.io/resources/articles/best-practices-in-api-testing/

Tema:
- Estratégias de testes
- Contratos
- Validações

---

### 2. REST API Testing Tutorial
Fonte:
https://www.postman.com/api-platform/api-testing/

Tema:
- Testes funcionais
- Automação
- Monitoramento

---

### 3. Martin Fowler - Test Pyramid
Fonte:
https://martinfowler.com/articles/practical-test-pyramid.html

Tema:
- Pirâmide de testes
- Estratégia de cobertura

---

### 4. OWASP API Security Top 10
Fonte:
https://owasp.org/API-Security/

Tema:
- Segurança em APIs
- Vulnerabilidades críticas

---

### 5. Google SRE Handbook (trechos)
Fonte:
https://sre.google/books/

Tema:
- Confiabilidade
- Observabilidade
- Qualidade em produção

---

# Engenharia de Prompts

## Prompt 1
"Explique a relação entre testes de contrato e qualidade em APIs com base nas fontes carregadas."

### Resposta obtida
- Contratos reduzem regressões
- Detectam incompatibilidades cedo
- Aumentam confiabilidade entre serviços

Referências:
Fonte 1 e Fonte 3

---

## Prompt 2
"Compare testes funcionais, contratos e segurança em APIs."

### Resultado
Boa resposta comparativa.

### Problema encontrado
A IA misturou testes de integração com contrato.

### Ajuste aplicado
Refinamento do prompt:

"Diferencie testes funcionais, testes de contrato e testes de segurança usando exemplos práticos."

Melhoria percebida:
Resposta mais objetiva.

---

## Prompt 3
"Crie um plano de estudos para QA Pleno evoluir em Quality Engineering."

Resultado:
Resposta útil para roadmap.

---

# Troubleshooting ("Cicatrizes")

## Dificuldade 1
Prompts genéricos retornavam respostas superficiais.

Solução:
Usar contexto + pedir comparação + solicitar exemplos.

---

## Dificuldade 2
Respostas sem referências explícitas.

Solução:
Adicionar:

"cite quais fontes embasam sua resposta"

---

## Dificuldade 3
Prompt muito amplo gerava mistura de conceitos.

Solução:
Quebrar em perguntas menores.

---

## Testes de APIs

Principais tipos:

### Funcionais
Validam regras de negócio.

### Contrato
Validam estrutura esperada entre consumidores e provedores.

### Segurança
Validam autenticação, autorização e exposição indevida.

---

## Glossário

| Conceito | Definição |
|---------|-----------|
| Contract Testing | Validação de acordos entre serviços |
| Test Pyramid | Estratégia de distribuição de testes |
| Observability | Capacidade de entender comportamento do sistema |
| Shift Left | Testar mais cedo no ciclo |
| API Security | Proteção contra vulnerabilidades |

---

# Prompts Reutilizáveis

## Para Revisão
Explique [tema] como se estivesse ensinando um QA Pleno.

## Para Comparações
Compare [conceito A] versus [conceito B] com exemplos.

## Para Resumos
Crie um resumo estruturado em tópicos sobre [tema].

## Para Troubleshooting
Quais erros comuns ao aprender [tema] e como evitá-los?

---
