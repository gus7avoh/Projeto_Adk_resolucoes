# Análise de Resoluções com Agentes de IA

Sistema multiagente que analisa resoluções e outros documentos regulatórios da **Arsae-MG**, a agência que regula os serviços de água e esgoto em Minas Gerais. O objetivo é identificar problemas no texto e gerar relatórios que apoiem a revisão das normas.

## Sobre o Projeto

A Arsae-MG produz um alto volume de documentos que orientam os serviços de água e esgoto. Uma nova norma precisa ser clara, bem escrita e coerente com as que já existem, e conferir tudo isso manualmente é um trabalho demorado.

O projeto foi pensado para analisar tanto as **regulações oficiais já publicadas** quanto as **que ainda seriam desenvolvidas** pela agência, em busca de:

* **Contradições:** trechos que entram em conflito dentro de um documento ou entre documentos.
* **Ambiguidades:** trechos que permitem mais de uma interpretação.
* **Erros ortográficos e gramaticais:** falhas de escrita que prejudicam a leitura ou o sentido da norma.

Ao final, os resultados são reunidos em um **relatório** em JSON, com os trechos problemáticos, sua localização no documento, uma explicação e, nos casos de ambiguidade e ortografia, sugestões de correção.

## Como Funciona

1. Os PDFs são lidos de uma pasta e convertidos para um formato que os agentes conseguem interpretar.
2. Parágrafos com texto riscado são descartados da análise.
3. Cada agente especializado analisa o conteúdo e procura um tipo de problema.
4. O agente gerente coordena o processo, valida as análises e reúne tudo na resposta final.

| Agente | Responsabilidade |
| --- | --- |
| Contradição | Encontrar conflitos entre normas |
| Ambiguidade | Apontar trechos com múltiplas interpretações e sugerir reescritas |
| Ortografia | Revisar ortografia e gramática |
| Gerente (`Adm_agentes`) | Orquestrar os agentes, validar os resultados e montar o relatório |

O MVP executa os agentes de contradição, ambiguidade e gerente. O de ortografia faz parte da segunda versão, que não foi concluída.

## Tecnologias

- Python
- Google ADK (Agent Development Kit)
- Gemini 2.5 Flash
- pdf2docx e python-docx, para extrair o texto dos PDFs

## Como executar

```bash
git clone https://github.com/gus7avoh/Projeto_Adk_resolucoes.git
cd Projeto_Adk_resolucoes

python -m venv .venv
```

Ative o ambiente virtual com `.\.venv\Scripts\Activate.ps1` (Windows) ou `source .venv/bin/activate` (Linux e macOS) e instale as dependências:

```bash
pip install google-adk python-dotenv pdf2docx python-docx
```

Copie `Adm_agentes/.env.example` para `Adm_agentes/.env` e preencha:

| Variável | Finalidade |
| --- | --- |
| `GEMINI_API_KEY` | Chave da API do Gemini |
| `DOCUMENTS_PATH` | Caminho da pasta com os PDFs a analisar |

O arquivo `.env` guarda suas chaves e não deve ser commitado.

Inicie a interface do ADK a partir da raiz e selecione o agente `Adm_agentes`:

```bash
adk web
```

## Estrutura do Repositório

```text
Projeto_Adk_resolucoes/
├── Adm_agentes/              # MVP, usado pela interface do ADK
│   ├── agent.py              # agentes de contradição, ambiguidade e gerente
│   ├── ferramentas.py        # leitura e conversão dos PDFs
│   └── documentos/           # documentos de exemplo
└── Adm_agentes_objetos/      # segunda versão, orientada a objetos (incompleta)
    ├── agent.py              # execução sequencial dos agentes
    ├── agentes/              # uma classe por agente, incluindo ortografia
    └── tools/                # leitura e conversão dos PDFs
```

## Desenvolvimento e MVP
Para o **Mínimo Produto Viável (MVP)**, utilizei a interface de conversa nativa do ADK. 

* **Otimização de Contexto:** Desenvolvi funções para extrair o texto dos PDFs e convertê-los em arquivos `.txt`. Isso reduziu drasticamente o consumo de tokens e melhorou a precisão da análise.
* **Fluxo Inicial:** No teste inicial, o **Agente Gerente** acionava as funções de conversão e passava os dados para o **Agente de Contradição**. O retorno era então formatado pelo Gerente e entregue ao usuário.

### Aprendizados Técnicos
* **Escolha do Modelo:** Após testes comparativos, o **Gemini 2.5 Flash** se destacou pela menor taxa de falhas e eficiência em relação ao GPT-4o na época.
* **Engenharia de Prompt:** Refinei as instruções utilizando **Markdown** dentro dos prompts para dar peso semântico a partes específicas das instruções, garantindo que a LLM compreendesse o contexto jurídico.

## Desafios Encontrados
Apesar do sucesso inicial e do feedback positivo dos superiores, a escala do projeto revelou limitações no framework utilizado:

> * **Paralelismo:** O ADK apresentava dificuldades para executar agentes em paralelo.
> * **Orquestração:** Havia instabilidade na garantia de execução da cadeia de agentes.
> * **Poluição de Contexto:** Ao passar informações entre agentes, o sub-agente muitas vezes perdia o foco de seu papel original devido ao excesso de dados do agente anterior.

## Conclusão e Futuro
Após cerca de 3 meses desenvolvendo esse projeto e alguns outros em paralelo, cheguei à conclusão de que seria melhor tentar outra abordagem e decidi migrar para o n8n, que era outra ferramenta que estava muito bem no mercado.
Essa experiência em meados de junho de 2025 foi o meu primeiro projeto com inteligência artificial. Infelizmente não consegui finalizar a entrega da melhor forma, muito pela falta de uma ferramenta adequada para o que eu precisava fazer, porém consegui aprender muito sobre o desenvolvimento de sistemas como esse. Hoje, com ferramentas mais adequadas como o LangGraph, tenho certeza que conseguiria desenvolver o sistema de uma forma muito mais eficiente.

## Autor

**Gustavo Henrique Alves Maciel**, projeto iniciado em junho de 2025 e relato escrito em março de 2026.

[GitHub](https://github.com/gus7avoh) · [LinkedIn](https://www.linkedin.com/in/gustavoham/)
