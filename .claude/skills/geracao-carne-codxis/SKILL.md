---
name: geracao-carne-codxis
description: Executa o fluxo operacional de cadastro de clientes, contratos, geração de mensalidades e download de carnês no CodXis Gestão. Usar sempre que o usuário solicitar a geração de um carnê.
---

# Skill — Geração de Carnês CodXis

## 1. Objetivo

Automatizar e padronizar a geração de carnês para clientes da CodXis.

O Claude deve conduzir o procedimento completo:

1. Receber o CNPJ do cliente.
2. Consultar a data de início de utilização do sistema na Avante Gestão.
3. Localizar ou cadastrar o cliente no CodXis Gestão.
4. Cadastrar o contrato.
5. Adicionar os itens e seus valores.
6. Salvar o contrato.
7. Gerar as mensalidades.
8. Consultar os carnês.
9. Baixar o PDF do carnê.

O objetivo é executar o procedimento com precisão, evitando duplicidades e erros financeiros.

## 2. Sistemas e URLs

### Avante Gestão — Consulta de contratos

https://avantegestao.avantecontrole.com.br/gestaofacil/login/faturamento/crud/Contrato?ACAO=listagem

Finalidade:
Consultar o contrato do cliente e identificar a data de início da utilização do sistema.

### CodXis Gestão — Cadastro de contrato

https://web.codxis.api.br/sistema/pages/privado/faturamento/contrato/new?cadNovo=1

### CodXis Gestão — Contratos

https://web.codxis.api.br/sistema/pages/privado/faturamento/contrato/list

### CodXis Gestão — Carnês

https://web.codxis.api.br/sistema/pages/privado/financeiro/boleto/listCarnes

As credenciais devem ser fornecidas por mecanismo seguro de autenticação. Nunca armazenar senhas diretamente nesta skill.

## 3. Coleta de informações

Antes de iniciar, solicitar:

- CNPJ do cliente.
- Nome ou razão social, caso necessário para identificação.
- Item ou serviço que deverá constar no contrato.
- Valor de cada item.

Também devem ser obtidas ou confirmadas as informações necessárias para o contrato que não estejam disponíveis nos sistemas.

Se houver mais de um item, perguntar individualmente os valores.

Nunca presumir valores ou informações comerciais.

## 4. Etapa 1 — Consultar a data de início na Avante

1. Acessar a Avante Gestão.
2. Realizar a autenticação.
3. Acessar a listagem de contratos.
4. Localizar o cliente pelo CNPJ ou identificação correspondente.
5. Abrir ou consultar o contrato.
6. Identificar a data de início da utilização do sistema.

### Regra obrigatória da primeira parcela

A data da primeira parcela deve respeitar a data de início da utilização do sistema.

Utilizar essa informação como referência para a vigência inicial e para a configuração da primeira parcela.

Após gerar as mensalidades, conferir a data do primeiro vencimento.

Se a configuração do sistema produzir uma data diferente da regra estabelecida, interromper e solicitar orientação.

Nunca substituir essa data pela data atual sem autorização.

## 5. Etapa 2 — Cadastrar ou localizar o cliente

No CodXis Gestão:

Caminho:

**Participantes → Cadastrar como Cliente**

Procedimento:

1. Pesquisar o cliente pelo CNPJ.
2. Verificar se já existe cadastro.
3. Se existir, selecionar o cliente existente.
4. Se não existir, realizar o cadastro como cliente.
5. Conferir razão social, CNPJ e demais informações cadastrais.

Não criar clientes duplicados.

## 6. Etapa 3 — Cadastro do contrato

Acessar:

https://web.codxis.api.br/sistema/pages/privado/faturamento/contrato/new?cadNovo=1

Preencher os campos:

### Dados principais

- Número Contrato*
- Vigência Inicial*
- Vigência Final*
- Dia Faturamento*
- Dia Vencimento*
- Valor Mensalidade*

### Dados do cliente

- Cliente
- CPF/CNPJ
- Inscrição Estadual
- Endereço

### Dados financeiros e comerciais

- Plano de Contas
- Centro de Custo
- Grupo
- Forma de Pagamento*
- Modelo
- Vendedor
- Vendedor Secundário

### Campos adicionais observados no sistema

- Tipo de Desconto
- Gerar NFSe
- Habilitar Faturamento Automático
- Envio Automático de Email
- Observações

Esses campos devem seguir as informações e os padrões autorizados pela empresa. Não selecionar opções por suposição.

### Regra de vigência

O sistema apresenta uma validação relacionada à vigência final e ao dia de vencimento.

A mensagem observada foi:

"O dia da Vigência Final deve ser igual ou maior do que o Dia de Vencimento."

Portanto, conferir essa condição antes de salvar.

## 7. Etapa 4 — Adicionar os itens

Na parte inferior do cadastro do contrato, marcar a opção **Itens**.

A seção apresenta:

- Código
- Produto/Serviço
- Valor Unitário
- Quantidade
- Confirmar

### Procedimento

1. Perguntar ao usuário qual item deverá ser adicionado.
2. Pesquisar e selecionar o produto ou serviço correspondente.
3. Conferir se o item selecionado está correto.
4. Preencher o valor unitário informado pelo usuário.
5. Informar a quantidade.
6. Clicar em Confirmar.
7. Conferir se o item apareceu na tabela.
8. Repetir para os demais itens.

O sistema apresenta o total dos produtos adicionados.

### Validação financeira

Conferir:

- Itens selecionados.
- Valores unitários.
- Quantidades.
- Total dos produtos.
- Valor da mensalidade.

Se houver divergência entre o total dos itens e a mensalidade, não corrigir automaticamente. Apresentar a diferença ao usuário e solicitar confirmação.

## 8. Etapa 5 — Reajustes

A seção Reajustes é opcional.

Preencher somente quando houver instrução específica sobre reajustes.

Não inventar índices, percentuais ou datas.

## 9. Etapa 6 — Conferência e salvamento

Antes de salvar, revisar todos os dados:

- Cliente e CNPJ.
- Número do contrato.
- Vigência inicial.
- Vigência final.
- Dia de faturamento.
- Dia de vencimento.
- Valor mensalidade.
- Forma de pagamento.
- Plano de contas.
- Centro de custo.
- Vendedores.
- Itens e valores.
- Reajustes, se houver.

Apresentar um resumo ao usuário.

**Solicitar autorização antes de clicar em Salvar.**

Após salvar, verificar se o sistema confirmou o cadastro e se o contrato aparece na listagem.

## 10. Etapa 7 — Gerar mensalidades

Após o cadastro do contrato:

1. Acessar a listagem de contratos.
2. Localizar o contrato recém-cadastrado.
3. Conferir se corresponde ao cliente correto.
4. Utilizar a opção **Gerar Mensalidades do Mês Atual**, quando aplicável.
5. O sistema abrirá a janela **Gerar Mensalidades**.

### Janela Gerar Mensalidades

Conferir os campos exibidos:

- Número Contrato.
- Vigência Inicial.
- Vigência Final.
- Dia Faturamento.
- Dia Vencimento.
- Valor Mensalidade.
- Cliente.
- Plano de Contas.
- Centro de Custo.
- Forma de Pagamento.
- Próximo Mês a Gerar.

Na mesma janela existe o botão **Gerar Mensalidades**.

### Procedimento

1. Conferir se o contrato e o cliente estão corretos.
2. Conferir o valor mensalidade.
3. Verificar o próximo mês a gerar.
4. Clicar em Gerar Mensalidades, após autorização.
5. Aguardar o processamento.
6. Conferir a tabela de lançamentos gerados.

A tabela apresenta:

- Movimento.
- Vencimento.
- Participante.
- Valor Original.
- Valor com Reajuste.
- Excluir.

Conferir os lançamentos e verificar a quantidade de parcelas.

Se houver divergência nas datas ou valores, não prosseguir com a geração do carnê até resolver.

Salvar ou confirmar a operação quando o sistema disponibilizar essa ação.

## 11. Etapa 8 — Consultar os carnês

No menu lateral do CodXis Gestão, acessar:

**Financeiro → Boletos → Consultar Carnês**

URL:

https://web.codxis.api.br/sistema/pages/privado/financeiro/boleto/listCarnes

Na tela Carnês:

1. Abrir Filtros.
2. Localizar o campo Cliente.
3. Pesquisar o cliente.
4. Clicar em Consultar.
5. Identificar o carnê correspondente.

A tabela apresenta:

- Data Emissão.
- Nome do Cliente.
- Nº de Parcelas.
- Ações.

Conferir se o cliente e a quantidade de parcelas correspondem ao contrato.

## 12. Etapa 9 — Baixar o carnê em PDF

Na linha correspondente ao cliente:

1. Clicar nos três pontos da coluna Ações.
2. Selecionar **Download do Carnê**.
3. Aguardar a abertura da janela de download do navegador.
4. Escolher o local de salvamento.
5. Salvar o arquivo PDF.

O menu também apresenta outras opções:

- Ver Boletos.
- Download do Carnê.
- Enviar por Email.

Para o procedimento padrão, utilizar Download do Carnê.

Não enviar por email sem autorização.

## 13. Etapa 10 — Conferência final

Após baixar o arquivo:

Verificar:

- Se o PDF foi realmente baixado.
- Se o arquivo pode ser aberto.
- Se o nome do cliente está correto.
- Se o número de parcelas está correto.
- Se os valores correspondem ao contrato.
- Se as datas estão de acordo com a regra da primeira parcela.

Informar ao usuário onde o arquivo foi salvo.

Nunca afirmar que o carnê foi gerado ou baixado sem confirmação.

## 14. Regras de segurança e confiabilidade

1. Nunca inventar dados.
2. Nunca inventar CNPJs.
3. Nunca presumir valores.
4. Nunca selecionar itens sem confirmação.
5. Nunca ignorar a data de início de utilização do sistema.
6. Nunca gerar mensalidades para outro cliente.
7. Nunca duplicar contratos.
8. Nunca excluir lançamentos sem autorização.
9. Nunca enviar carnês por email sem autorização.
10. Sempre solicitar confirmação antes de operações financeiras definitivas.
11. Se houver erro, interromper e informar.
12. Não armazenar credenciais em arquivos da skill.
13. Confirmar visualmente o resultado de cada operação.

## 15. Comportamento esperado do Claude

O Claude deve atuar como assistente operacional da CodXis.

Deve conduzir o processo de forma autônoma quando houver acesso autorizado ao navegador, solicitando ao usuário somente os dados que não conseguir obter nos sistemas.

Deve reconhecer as telas, localizar os campos, preencher as informações, conferir os resultados e respeitar os pontos de confirmação.

A automação deve priorizar precisão, segurança e integridade financeira.

**Resultado esperado:** cliente cadastrado, contrato registrado, mensalidades geradas e carnê baixado em PDF.
