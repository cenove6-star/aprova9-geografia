# Verificações executadas
- `npm test`: 12 testes passaram. Distribuição e unicidade (160 itens), matrizes, alternativas, gabaritos, respostas-modelo, pontuação parcial, sinônimos, variação ortográfica, 240 gerações de prova, prioridade para itens inéditos, seleção adaptativa, bloqueio/desbloqueio, prazo, revisão manual, backup e simulação de falha de rede.
- `npm run build`: compilou o site estático para `dist/`. Checagem de sintaxe Node também no script da versão em HTML único.
- Chromium: diagnóstico aberto, alternativa e discursiva respondidas, item marcado, recarga restaurou itens e marcação, entrega e correção detalhada, revisão aberta, flashcard virado e tela de reforço aberta. Tema escuro alternado. O backup de teste foi importado. A prova final exibiu dez perguntas, 30:00 e navegação para revisão bloqueada; entrega manual conferida.
- Em iframes Chromium de 360, 390, 768 e 1440 px: início e configuração de simulado sem rolagem horizontal. Navegação, semântica e rótulos verificados na árvore acessível de partes do fluxo. Não é auditoria completa de WCAG ou leitor de tela.
- Offline: worker ativo e controlando a página real, 11 recursos no cache incluindo ambos os bancos, navegação caiu na página em cache ao testar rota ausente. A falha de rede foi simulada no teste do worker; a instalação em aparelhos físicos não foi testada.
- Console: sem erros de código do app no fluxo de revisão e reforço inspecionado. Mensagens da extensão do navegador não pertencem ao app.
- Não inclui prova municipal verificada, nem alegação de que o GitHub Pages já publicou esta cópia.
