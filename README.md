# Geração de Carnês CodXis — Skill para Claude Code

Skill do [Claude Code](https://claude.com/claude-code) que automatiza o fluxo de geração de carnês no **CodXis Gestão**. O processo vai do cadastro do cliente até o download do carnê em PDF, com pontos de conferência e confirmação antes de cada operação financeira.

## Visão geral

Gerar um carnê envolve dois sistemas e várias telas: consultar a data de início na Avante Gestão, cadastrar cliente e contrato, lançar itens, gerar mensalidades e baixar o PDF. Feito à mão, esse processo está sujeito a erros como clientes duplicados, datas de vencimento incorretas e valores divergentes.

Esta skill padroniza o procedimento. Com ela, o Claude conduz o fluxo pelo navegador (via [Claude in Chrome](https://claude.com/chrome)), pede ao usuário só o que não consegue obter nos sistemas e para para pedir autorização antes de qualquer ação definitiva.

## Fluxo automatizado

```mermaid
flowchart LR
    A[CNPJ do cliente] --> B[Avante Gestão<br/>data de início]
    B --> C[CodXis<br/>localizar/cadastrar cliente]
    C --> D[Cadastrar contrato<br/>+ itens e valores]
    D --> E{Autorização}
    E --> F[Gerar mensalidades]
    F --> G{Autorização}
    G --> H[Consultar carnês]
    H --> I[Download do PDF]
    I --> J[Conferência final]
```

| Etapa | Sistema | Ação |
|------:|---------|------|
| 1 | Avante Gestão | Consulta a data de início de utilização do sistema |
| 2 | CodXis Gestão | Localiza ou cadastra o cliente (sem duplicar) |
| 3 | CodXis Gestão | Cadastra o contrato (vigência, vencimento, forma de pagamento) |
| 4 | CodXis Gestão | Adiciona itens e valida o total em relação à mensalidade |
| 5 | CodXis Gestão | Configura reajustes, só quando houver instrução |
| 6 | CodXis Gestão | Revisa os dados e salva o contrato, **após autorização** |
| 7 | CodXis Gestão | Gera as mensalidades, **após autorização** |
| 8 | CodXis Gestão | Consulta o carnê do cliente |
| 9 | CodXis Gestão | Baixa o carnê em PDF |
| 10 | — | Confere o arquivo final (cliente, parcelas, valores e datas) |

## Princípios de segurança

A skill foi escrita para priorizar a **integridade financeira**:

- **Nada é presumido.** CNPJs, valores, itens e opções comerciais vêm do usuário ou dos sistemas, nunca de suposição.
- **Confirmação humana** antes de salvar contratos e gerar mensalidades.
- **Regra da primeira parcela:** o vencimento inicial respeita a data de início de uso do sistema. Se o resultado divergir, o processo é interrompido.
- **Sem duplicidade:** o cliente e o contrato são verificados antes do cadastro.
- **Sem ações não solicitadas:** nada de exclusão de lançamentos ou envio de carnês por e-mail sem autorização.
- **Credenciais fora do repositório:** a autenticação usa a sessão já aberta no navegador do usuário.
- **Verificação visual** do resultado de cada operação. Nenhuma etapa é dada como concluída sem confirmação.

## Pré-requisitos

- [Claude Code](https://claude.com/claude-code) instalado
- Extensão [Claude in Chrome](https://claude.com/chrome) instalada e conectada
- Acesso autorizado à **Avante Gestão** e ao **CodXis Gestão**, com login já feito no Chrome

## Instalação

Clone o repositório e abra o Claude Code na pasta do projeto:

```bash
git clone <url-deste-repositorio>
cd geracao-carne-codxis
claude
```

A skill fica em `.claude/skills/` e é carregada sozinha nesse diretório.

Para usá-la em qualquer projeto, copie a pasta para as skills do usuário:

```bash
cp -r .claude/skills/geracao-carne-codxis ~/.claude/skills/
```

## Uso

Chame a skill diretamente:

```
/geracao-carne-codxis
```

Ou faça o pedido em linguagem natural:

```
Gere o carnê do cliente com CNPJ 00.000.000/0000-00
```

O Claude pede os dados que faltarem (itens, valores e informações comerciais), executa o fluxo e apresenta um resumo para aprovação nos pontos críticos.

## Estrutura do repositório

```
.
├── .claude/
│   └── skills/
│       └── geracao-carne-codxis/
│           └── SKILL.md      # Definição completa do procedimento
└── README.md
```

## Personalização

Todo o procedimento está em [`SKILL.md`](.claude/skills/geracao-carne-codxis/SKILL.md), escrito em linguagem natural. Para ajustar o fluxo, edite as seções do arquivo, por exemplo:

- URLs dos sistemas (seção 2)
- Campos obrigatórios do contrato (seção 6)
- Regras de validação financeira (seção 7)
- Regras de segurança (seção 14)
