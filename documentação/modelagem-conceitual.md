# Modelagem Conceitual Primária

> **Nota:** Os dados utilizados nos exemplos deste documento são fictícios e servem apenas para representar o funcionamento do sistema.

## 1. Visão geral

O CasaTemBoleto é um sistema para organizar as despesas comuns de uma residência e realizar o rateio dos valores entre os moradores pagantes.

O usuário cadastra as despesas da casa, informando seus dados principais, como nome, valor, período, vencimento e observações. O sistema reúne as despesas cadastradas, calcula o valor total e divide esse valor igualmente de acordo com o número de pagantes.

Ao final, o sistema apresenta as despesas, o total da casa, o valor correspondente a cada pagante e uma chave PIX. Essas informações podem ser utilizadas para gerar um documento em PDF para impressão ou compartilhamento.

O projeto foi inicialmente criado para uso pessoal e familiar. A primeira versão possui uma estrutura mais estática, enquanto esta modelagem registra também a evolução planejada do sistema.

---

## 2. Conceito inicial

A ideia inicial do sistema consiste em:

```text
Cadastrar despesas
        ↓
Reunir os valores
        ↓
Calcular o total
        ↓
Dividir entre os pagantes
        ↓
Apresentar os valores
        ↓
Gerar PDF
```

### Entradas

* Nome da conta
* Data da despesa
* Valor
* Data de vencimento, caso exista
* Observação
* Número de pagantes
* Chave PIX

### Processamento

* Armazenar as despesas em uma lista
* Calcular o total das despesas
* Dividir o total pelo número de pagantes
* Preparar os dados para apresentação

### Saídas

* Lista de despesas
* Total da casa
* Valor individual de cada pagante
* Chave PIX
* PDF

---

## 3. Evolução da modelagem

A segunda versão da ideia adiciona informações e comportamentos que não estavam presentes na primeira versão.

As principais alterações são:

* Identificação da casa
* Identificação do mês das contas
* Edição de despesas
* Exclusão de despesas
* Cadastro dos integrantes da casa
* Cálculo individual por integrante
* Cadastro de chave PIX
* Geração de PDF
* Data e horário de geração do PDF
* Nome personalizado para o arquivo PDF
* Feedback visual durante a geração do PDF

---

## 4. Estrutura do sistema

### Casa

A casa possui:

* Nome da casa
* Mês de referência

### Despesas

Cada despesa possui:

* Nome da conta
* Data da despesa
* Valor
* Data de vencimento, caso exista
* Observações

Cada despesa poderá ser:

* Cadastrada
* Editada
* Excluída

### Integrantes

Cada integrante possui:

* Nome

A quantidade de integrantes cadastrados é utilizada para realizar o rateio dos valores.

### PIX

* Chave PIX da casa

A chave PIX é utilizada para compor o resultado apresentado e o PDF.

### PDF

O documento apresenta:

* Nome da casa
* Mês das contas
* Data e horário de geração
* Lista das despesas
* Total das despesas
* Divisão dos valores entre os integrantes
* Chave PIX
* Aviso para conferência dos dados

---

## 5. Entradas do sistema

### Dados da casa

* Nome da casa
* Mês de referência

### Dados das despesas

* Nome
* Data
* Valor
* Vencimento
* Observação

### Dados dos integrantes

* Nome do integrante

### Dados para pagamento

* Chave PIX

---

## 6. Processamento

O sistema deverá:

1. Receber os dados das despesas.
2. Armazenar as despesas durante a utilização do sistema.
3. Permitir a edição e exclusão das despesas.
4. Somar os valores das despesas.
5. Identificar a quantidade de integrantes.
6. Dividir o valor total igualmente entre os integrantes.
7. Organizar os dados para apresentação.
8. Gerar o documento em PDF.
9. Registrar no PDF a data e o horário de sua geração.

---

## 7. Saídas

### Na aplicação

* Despesas cadastradas
* Total das despesas
* Integrantes cadastrados
* Valor correspondente a cada integrante
* Chave PIX
* Estado da geração do PDF

### No PDF

```text
CASA EXEMPLO

Contas do mês de agosto de 2026

Gerado em: 16/07/2026 às 21:34

--------------------------------

Água ............. R$ 98,00
Energia .......... R$ 172,00
Internet ......... R$ 90,00

--------------------------------

TOTAL ............ R$ 1.130,00

--------------------------------

Divisão de valores

pagante 1 .............. R$ 282,50
pagante 2 ........... R$ 282,50
pagante 3 .......... R$ 282,50
pagante 4 ........... R$ 282,50

--------------------------------

PIX

xxxxxxxxxxxxxxxxxxxx

⚠ Confira os dados antes de realizar o pagamento.
```

---

## 8. Comportamento da interface

### Cadastro de despesa

O usuário deverá encontrar os campos:

```text
Nome da conta:
De quando foi?
Quanto foi?
Quando vence? (se tiver)
Alguma observação?

[Salvar conta]
```

### Lista de despesas

Cada despesa deverá apresentar seus dados e, quando aplicável, os controles:

```text
[EDITAR] [EXCLUIR]
```

### Cadastro de integrante

```text
[Nome ____________________________] [Adicionar integrante]
```

### PIX

```text
Chave PIX:

[____________________________]

[Copiar chave]
```

### Geração do PDF

Antes da geração:

```text
[Baixar como PDF]
```

Durante a geração:

```text
BAIXANDO...
```

Após a conclusão:

```text
✓ PDF pronto
```

---

## 9. Geração do arquivo PDF

O nome do arquivo deverá seguir o padrão:

```text
NOME_DA_CASA_Mês_Ano.pdf
```

Exemplo:

```text
CASA_EXEMPLO_Agosto_2026.pdf
```

O PDF deverá apresentar a data e o horário em que foi gerado.

A aplicação deverá obter essas informações no momento da geração do documento.

---

## 10. Representação conceitual

```text
              CASA
                │
        ┌───────┴───────┐
        │               │
     DESPESAS       INTEGRANTES
        │               │
        └───────┬───────┘
                │
             CÁLCULO
                │
        ┌───────┴───────┐
        │               │
      TOTAL          RATEIO
        │               │
        └───────┬───────┘
                │
              PIX
                │
                ↓
              PDF
```

---

## 11. Protótipo conceitual

```text
___________________________________________________________

Adicionar uma conta

Nome da conta:
De quando foi?
Quanto foi?
Quando vence? (se tiver)
Alguma observação?

[Salvar conta]

___________________________________________________________

Despesas

^^Água ............ R$ 98,00
--dia/Mês/ano
--Vencimento [dia/mês/ano]
--Observação--
    *
    *
    *
    *

[EDITAR] [EXCLUIR]

^^Energia ......... R$ 172,00
--dia/Mês/ano
--Vencimento [dia/mês/ano]
--Observação--
    *
    *
    *
    *

[EDITAR] [EXCLUIR]

^^Internet ........ R$ 90,00
--dia/Mês/ano
--Vencimento [dia/mês/ano]
--Observação--
    *
    *
    *
    *

[EDITAR] [EXCLUIR]

^^Mercado ......... R$ 650,00
[EDITAR] [EXCLUIR]

^^Gás ............. R$ 120,00
[EDITAR] [EXCLUIR]

----------------------
Total: R$ 1.130,00

___________________________________________________________

[Nome ____________________________] [Adicionar integrante]

Divisão de valores

pagante 1 ............. R$ 282,50
pagante 2 .......... R$ 282,50
pagante 3 ......... R$ 282,50
pagante 4 .......... R$ 282,50

___________________________________________________________

PIX

Chave PIX:
[____________________________]

[Copiar chave]

___________________________________________________________

⚠ Confira os dados antes de realizar o pagamento.

[Baixar como PDF]
```

---

## 12. Estado atual

A versão atual do projeto possui uma implementação estática e foi desenvolvida inicialmente para uso pessoal e familiar.

A modelagem apresentada representa tanto o funcionamento inicial do projeto quanto sua evolução planejada.

Funcionalidades previstas que podem ainda não estar implementadas:

* Cadastro dinâmico da quantidade de integrantes
* Cadastro da chave PIX pelo usuário
* Edição de despesas
* Exclusão de despesas
* Geração dinâmica do PDF
* Personalização do nome do arquivo
* Feedback visual durante a geração do PDF

A implementação poderá ser atualizada conforme essas funcionalidades forem desenvolvidas.
