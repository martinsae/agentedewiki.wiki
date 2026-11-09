# Arquitetura e Ferramentas

Documentação da estrutura e tecnologias do projeto **agentedewiki**.

## Estrutura do Projeto

```
agentedewiki/
└── README.md          # Descrição do projeto
```

## Tecnologias Utilizadas

| Tecnologia | Descrição |
|------------|-----------|
| **GitHub** | Hospedagem do repositório e wiki |
| **Git** | Controle de versão |
| **GitHub Wiki** | Plataforma de documentação |

## Componentes Principais

### Agente de Wiki

O agente é o componente central responsável por:

1. **Análise** — Examinar o conteúdo de um repositório GitHub
2. **Identificação** — Localizar arquivos relevantes (README, código-fonte, configurações)
3. **Geração** — Criar páginas wiki estruturadas e formatadas

## Fluxo de Trabalho

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Recebe URL do  │ ──▶ │  Analisa o      │ ──▶ │  Clona wiki do  │
│  repositório    │     │  repositório    │     │  GitHub         │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
                                                        ▼
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Publica as     │ ◀── │  Gera páginas   │ ◀── │  Identifica     │
│  alterações     │     │  da wiki        │     │  arquivos       │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

## Páginas Geradas

- **Home.md** — Visão geral do projeto e links
- **Getting-Started.md** — Guia de instalação e uso
- **Architecture-and-Tools.md** — Estrutura e tecnologias

---

← Voltar para [[Home]]
