# Playbook Resultado Primeiro

## Da pasta vazia ao primeiro relatório

1. Crie a pasta com `mkdir -p resultado-primeiro/{kit,exemplos}`.
2. Copie para `kit/` os modelos de [ficha](kit/ficha.md), [relatório](kit/relatorio.md), [slides](kit/slides.md), [proposta](kit/proposta.md), [conferência](kit/checklist.md) e o [pedido para IA](kit/PROMPT.md). Os arquivos contêm os campos completos.
3. Coloque em `exemplos/` uma versão publicada ou simulada sem dados confidenciais. Use [diretoria](exemplos/diretoria.md) ou [venda](exemplos/venda.md) como ensaio.
4. Em cada ciclo, duplique a ficha por decisão. Anote os nomes e datas das fontes. Escolha o formato correspondente e faça a conferência.
5. Atribua a alguém a revisão. Após a reunião ou envio, registre quem decidiu, o que foi decidido e a data em que a decisão será reavaliada.

```mermaid
flowchart LR
    A[Dados, público e decisão] --> B[Ficha]
    B --> C[Relatório, slides ou proposta]
    C --> D[Conferência e envio]
    D --> E[Decisão e acompanhamento]
```

## Teste do fluxo

- Entregue só a abertura do caso de diretoria para outra pessoa. Ela deve identificar a queda de 10 para 7 horas, que foi um piloto e o pedido de R$ 12 mil. Confirme a conta com `python3 -c 'print((10-7)/10*100)'`, que retorna `30.0`.
- Abra o caso comercial. A pessoa deve identificar 48 horas como base observada no exercício, 24 horas como meta e quatro semanas como prazo do piloto.
- Se a peça falhar no teste, reescreva a abertura e revise fonte, escopo e pedido. Reaplique a cada relatório recorrente e atualize a ficha no prazo acordado.
