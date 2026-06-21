# Conferência Express — Android Nativo By Maicon

Aplicativo Android nativo para conferência inteligente de Analítico x Ordem de Compra, com módulos separados, revisão manual obrigatória e alertas preventivos.

## Funções principais

- Conferir proteínas
- Conferir perecíveis
- Conferir hortifruti
- Conferir químicos
- Conferência total
- Revisão manual antes do relatório final
- Seleção dos itens que entram no PDF
- Relatório PDF, Excel e resumo WhatsApp
- Histórico local SQLite
- Memória de pendências
- Alertas às 06:00 e 12:00 com janelas 24h, 48h e 72h
- Debug automático quando a extração do PDF/O.C. ficar baixa
- Fallback de salvamento em Downloads/ConferenciaExpress

## Segurança operacional

O app cruza os itens do Analítico com a O.C. item por item, por código e unidade quando disponível. Quando o app não encontra correspondência segura, mantém a divergência para revisão manual. Nenhum relatório final é emitido sem aprovação manual na tela.

## Build

Use GitHub Actions: **Build APK Android Nativo - Conferência Express**.
