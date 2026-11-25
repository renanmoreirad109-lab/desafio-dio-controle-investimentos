# Desafio DIO — Ferramenta de Controle de Investimentos

## Objetivo
Planilha educacional para simular aportes mensais e projeções de patrimônio em fundos imobiliários (FIIs).

## Estrutura
- **SIMULADOR**: salário, percentual de aporte, aporte mensal, taxa estimada, perfil, projeções de 2, 5, 10, 20 e 30 anos, distribuição por tipo de FII e gráfico.
- **CONFIGURACOES**: parâmetros editáveis e percentuais ilustrativos por perfil.

## Como usar
1. Abra o arquivo `Desafio_DIO_Controle_Investimentos.xlsx`.
2. Na aba **CONFIGURACOES**, altere salário, percentual de aporte, rentabilidade mensal e investimento inicial.
3. Na aba **SIMULADOR**, escolha o perfil Conservador, Moderado ou Arrojado na célula B10.
4. Confira as projeções e a distribuição mensal sugerida por tipo de FII.

## Fórmulas e recursos
- Intervalos nomeados: `salario_mensal`, `percentual_aporte`, `taxa_mensal`, `investimento_inicial`, `aporte_mensal` e `perfil_investidor`.
- Projeção com a função financeira `FV` (valor futuro).
- Busca da alocação por chave composta `Perfil|Tipo de FII`, usando `VLOOKUP` (PROCV) com chave composta.
- Validação de dados para seleção do perfil.
- Gráfico de pizza para visualizar a distribuição.

## Premissas e cuidados
Os valores iniciais e as alocações são exemplos didáticos. A taxa mensal é uma hipótese constante para fins de simulação, não uma previsão. Fundos imobiliários apresentam riscos, oscilações de preço e rendimentos não garantidos. Esta planilha não constitui recomendação de investimento.
