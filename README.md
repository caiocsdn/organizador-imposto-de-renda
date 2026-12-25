# Organizador do Imposto de Renda

Ferramenta em Excel que reúne, em um só lugar, as informações usadas na declaração de Imposto de Renda. Tem menu de navegação, listas suspensas, validação automática, controle de pendências e links rápidos para os serviços oficiais. Não usa macros.

![Tela inicial](images/inicio.png)

## Arquivos

| Arquivo | Para que serve |
|---|---|
| [organizador-imposto-de-renda.xlsx](organizador-imposto-de-renda.xlsx) | Modelo em branco, pronto para preencher |
| [organizador-imposto-de-renda-exemplo.xlsx](organizador-imposto-de-renda-exemplo.xlsx) | Versão com dados fictícios, para ver a ferramenta funcionando |

> **Privacidade:** nunca publique o arquivo preenchido com dados reais. Para protegê-lo com senha, use *Arquivo > Informações > Proteger Pasta de Trabalho > Criptografar com Senha*.

## Como usar

1. Baixe o modelo em branco e confirme o ano-calendário na aba **Início**.
2. Preencha **Titular** e **Dependentes**. Os nomes passam a aparecer nas listas das outras abas.
3. Registre rendimentos, pagamentos, bens e dívidas ao longo do ano.
4. Marque os documentos recebidos no checklist.
5. Volte ao **Início** para ver o que falta e consulte o **Resumo** na hora de declarar.

Só as células amarelas devem ser preenchidas. As cinzas são calculadas.

## O que há em cada aba

| Aba | Conteúdo |
|---|---|
| Início | Andamento, totais do ano, links rápidos e ano-calendário |
| Titular | Dados pessoais, com conferência campo a campo |
| Dependentes | Nome, CPF, nascimento e parentesco |
| Rendimentos | Valores recebidos, INSS e imposto retido |
| Pagamentos | Saúde, educação, previdência, doações e outros |
| Bens | Valores em 31/12 do ano anterior e do ano-calendário |
| Dívidas | Empréstimos e saldos em aberto |
| Documentos | Checklist do que reunir e onde conseguir |
| Resumo | Totais por tipo, categoria e grupo, e patrimônio líquido |
| Listas | Opções dos menus suspensos |

## Validações

![Aba de pagamentos com pendências](images/pagamentos.png)

Existem duas camadas. A validação de dados recusa a entrada errada na digitação. A coluna **Situação** confere a linha inteira, inclusive quando o valor foi colado.

| Verificação | O que acontece |
|---|---|
| CPF e CNPJ | Os dígitos verificadores são calculados, com ou sem pontuação |
| CNPJ alfanumérico | O formato novo, com letras, também é aceito |
| Datas | Precisam estar dentro do ano-calendário |
| Valores | Não podem ser negativos. Reembolso, INSS e imposto retido não passam do valor principal |
| Listas | Só aceitam as opções previstas |
| Campos obrigatórios | A linha mostra "Falta preencher" |
| Comprovantes | A linha mostra "Falta comprovante" |
| Repetições | Avisa sobre lançamentos possivelmente duplicados e CPF repetido |
| E-mail, telefone, CEP e UF | O formato é conferido na aba Titular |

O arquivo de exemplo tem erros propositais, como um CPF inválido, para mostrar os avisos.

## Como funciona por dentro

- **Dígito verificador:** `SOMARPRODUTO`, `EXT.TEXTO` e `MOD` multiplicam cada caractere pelo seu peso e comparam o resto com o dígito informado. No CNPJ, `CÓDIGO` converte letras em números.
- **Totais:** `SOMASES` agrupa os lançamentos por tipo, categoria e grupo.
- **Duplicidade:** `CONT.SES` procura linhas com a mesma data, documento, classificação e valor.
- **Lista de pessoas:** `DESLOC` e `CONT.VALORES` fazem a lista crescer conforme os dependentes são cadastrados.
- **Navegação:** cada botão é uma forma com link interno para a aba.
- **Intervalos nomeados:** `ano_calendario`, `lista_pessoas`, `lista_categorias`, `lista_tipos_rendimento`, `lista_grupos`, `lista_parentesco`, `lista_status`, `lista_sim_nao` e `lista_uf`.
- **Proteção:** só as células de entrada ficam liberadas. Não há senha: use *Revisão > Desproteger Planilha* para explorar as fórmulas.

## Resumo

![Resumo para a declaração](images/resumo.png)

## Outras telas

[Titular](images/titular.png) · [Dependentes](images/dependentes.png) · [Rendimentos](images/rendimentos.png) · [Bens](images/bens.png) · [Documentos](images/documentos.png)

## Testes

A versão de exemplo foi testada no Excel para Windows: nenhuma fórmula com erro e 144 verificações aprovadas, entre elas CPFs e CNPJs válidos e inválidos, regras de digitação, destinos dos botões e totais do resumo.

## Limites

- Não calcula o imposto devido, não aplica limites de dedução e não envia a declaração.
- Um gasto registrado aqui não é necessariamente dedutível. Confira as regras do ano na [Receita Federal](https://www.gov.br/receitafederal/pt-br/assuntos/meu-imposto-de-renda).
- A conferência de CPF e CNPJ verifica só o cálculo dos dígitos, não se o documento existe.
- Cabem até 20 dependentes, 50 dívidas e 200 linhas em cada uma das abas Rendimentos, Pagamentos e Bens.
