# Benchmark em hardware fraco

Método do Fabricio no RenderReal (wfyder/rendereal), registrado em 2026-12-17 a pedido dele.
Use ao medir performance de pipeline, modelo ou sistema em máquina comum — sem GPU boa, sem
CUDA, celular ou notebook fraco — seja para prova de capacidade, seja para decidir arquitetura.

## Antes de medir

- Escreva a pergunta que o número responde ("cabe em tempo real neste notebook?", "qual
  modelo troca sem perder o prazo?"). Medição sem pergunta vira número de vitrine.
- Fixe o contexto e registre: hardware exato (CPU, GPU integrada, RAM), sistema, runtime e
  versão, resolução/entrada, precisão (FP16, INT8), threads e o que mais rodava junto.
  Número sem contexto não é comparável depois.
- Defina o marco de pronto antes: o limiar que conta como sucesso (ex.: latência de ponta a
  ponta abaixo de X ms, erro métrico abaixo de Y contra referência real).

## Como medir

- Meça de ponta a ponta e por etapa. O gargalo costuma estar numa etapa só (no RenderReal,
  profundidade a ~5 Hz enquanto detecção rodava a ~22 Hz); média global esconde isso.
- Em pipeline assíncrono multi-taxa, reporte a taxa de cada etapa separada e a latência do
  caminho completo, dizendo qual etapa espera qual.
- Rode mais de uma vez e reporte mediana e pior caso, não o melhor run. Descarte o aquecimento
  (primeiros segundos) e diga que descartou.
- Meça erro contra referência real quando houver verdade de campo (distância conhecida,
  gabarito, fixture numérica). "Funciona na demo" não é resultado; erro medido é.
- Guarde fixtures numéricas para regressão: o mesmo input deve produzir saída dentro da
  tolerância depois de cada mudança, com teste automatizado.

## Como registrar

- Tabela curta: configuração, etapa, número, data. README enxuto com os números e o
  hardware ao lado, para um avaliador entender em dois minutos.
- Diga o que o número não prova: hardware diferente, entrada diferente e escala maior são
  extrapolações, rotule como tal.
- Quando o número piorar após uma correção de qualidade (alinhamento, precisão), registre os
  dois: número antigo com a ressalva e número novo. Esconder regressão destrói a credibilidade
  do resto.

## Armadilhas

- Comparar com número de marketing de fornecedor medido em hardware de datacenter.
- Medir só o modelo e esquecer pré/pós-processamento, cópia de memória e renderização.
- Otimizar a etapa rápida porque é a fácil de otimizar.
- Declarar "tempo real" pela taxa de uma etapa enquanto o caminho completo atrasa.

## Entrega

- Português direto: pergunta, contexto, tabela de números, leitura honesta do gargalo e o
  próximo passo que o número sugere. Sem emoji, sem superlativo sem número ao lado.
