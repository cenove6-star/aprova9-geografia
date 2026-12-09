# Aprova9 — Recuperação de Geografia
Aplicativo de estudo independente para o 9º ano: **Globalização** e **Oriente Médio**. Não é uma prova oficial nem garante nota na recuperação. Nenhuma cidade, escola, identificação do aluno ou dados do aparelho são enviados pelo aplicativo.

## Começar agora
- **Sem instalar nada:** abra `Aprova9-offline.html` no Chrome, Brave, Edge ou Firefox. É um arquivo único com todos os recursos. Descompacte antes de abrir. Alguns navegadores limitam o armazenamento de arquivos locais; exporte um backup nas configurações para não depender disso.
- **Versão web:** a pasta `dist/` está compilada. Sirva-a via HTTPS (ou localhost para testar). Não abra o `dist/index.html` por duplo clique: é a versão web, com módulos separados.
- **Desenvolvimento:** use Node.js 22 ou mais recente. `npm test` executa os testes; `npm run build` monta `dist/` sem dependências npm. Para servir localmente com Python instalado: `python -m http.server 8000 --directory dist`, abra `http://localhost:8000`. A versão de arquivo único é regenerada com `node montar-offline.mjs`.

## Ciclo de estudo
1. Comece pelo diagnóstico de 10 questões. Ele mantém enunciados, matriz, alternativas e gabarito do roteiro fornecido. Depois vêm novas questões autorais.
2. Entregue a prova. A correção mostra pontos por questão, respostas, explicações e desempenho nos dois blocos.
3. Estude os tópicos marcados. Acerto parcial ou erro entra na revisão. Aulas, exemplos, flashcards e reforço ficam disponíveis fora da prova final.
4. Acerte **duas questões distintas seguidas** em cada tópico pendente. Uma repetição imediata não conta como outro acerto; um erro interrompe a sequência. Depois é liberado outro simulado.
5. Na **Recuperação Final** você tem 30 minutos e não pode abrir aulas dentro do site. O prazo continua após recarregar. Se o app estiver fechado ao vencer, ele registra a entrega ao reabrir.
6. Busque três notas seguidas de 8 ou mais em provas distintas, de preferência avançadas. Isso é uma meta de estudo, não uma previsão de aprovação.

## Questões e nota
Há 150 questões autorais: 15 em cada um dos dez conteúdos, cinco por nível. Além delas há dez questões fixas no diagnóstico. Todas as provas cobrem um item por conteúdo e incluem uma leitura de fluxo, gráfico ou tabela. As alternativas são embaralhadas nas provas geradas; o diagnóstico preserva as letras fornecidas. A seleção prefere questões inéditas, evita as três provas mais recentes e pode reutilizar itens quando o banco de um tema se esgota. Diagramas são didáticos e têm números fictícios.

As discursivas têm quatro critérios de 0,25 ponto. O corretor local reconhece termos alternativos, acentos e pequenas diferenças de escrita, mas não entende sentido, ironia ou negação de maneira confiável. A nota é **estimada** e pode ser ajustada manualmente comparando a resposta ao modelo. O aplicativo não usa IA semântica nem serviços externos de correção. Por ser um simulado de estudo com funcionamento offline, o banco e o gabarito podem ser lidos no código-fonte; não é um sistema antifraude.

## Salvamento
O progresso fica no LocalStorage daquele navegador e endereço. Não sincroniza entre aparelhos ou entre a versão local e a publicada. Exporte um JSON nas configurações e importe no outro navegador para transferir. Importar substitui o progresso local e pede confirmação. Navegação privada, limpeza de dados ou políticas do navegador podem apagar ou bloquear o progresso. No painel, o tempo soma provas e exercícios corrigidos.

A versão web tem manifesto e service worker. Depois da primeira visita bem-sucedida com o cache instalado, o banco, os estilos e as telas principais funcionam sem rede. Instalação como PWA depende do navegador; use o menu “Instalar app” ou “Adicionar à tela inicial”, se disponível.

## Republicar ou hospedar outra cópia no GitHub Pages
**Opção recomendada para subir o código completo:**
1. Na sua conta do GitHub, crie um repositório **público**, vazio, chamado `aprova9-geografia`. Use a branch `main`.
2. Envie a pasta do projeto (incluindo `.github/workflows/pages.yml`, mas não dados pessoais, backups nem arquivos de trabalho). Pelo terminal, abra a pasta extraída e execute:
   ```bash
   git init -b main
   git add .
   git commit -m "Publica Aprova9"
   git remote add origin https://github.com/SEU-USUARIO/aprova9-geografia.git
   git push -u origin main
   ```
3. Em **Settings → Pages → Build and deployment → Source**, escolha **GitHub Actions**.
4. Se o primeiro push rodou antes da configuração, abra **Actions → Publicar Aprova9 → Run workflow** e escolha `main`.
5. Espere o deploy concluir. Copie o URL publicado exibido em **Settings → Pages**. Abra-o em uma janela anônima para verificar acesso público antes de mandar aos colegas. O ZIP não inclui credenciais.

**Opção só pela interface, usando a versão já compilada:** suba todos os arquivos **de dentro de** `dist/` para a raiz de um repositório público. Mantenha a pasta `src/` com os arquivos dentro dela. Garanta que `index.html` e `sw.js` apareçam na raiz. Use **Settings → Pages → Deploy from a branch → main → / (root) → Save**. Se a interface omitir o arquivo vazio `.nojekyll`, crie-o na raiz antes de publicar.

[Guia oficial de publicação do GitHub Pages](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Referências conferidas
- [Globalização, 9º ano — Planejamentos de Aula](https://planejamentosdeaula.com/globalizacao-prova-de-geografia-para-o-9o-ano/)
- [Oriente Médio, 9º ano — Planejamentos de Aula](https://planejamentosdeaula.com/prova-de-geografia-oriente-medio-para-o-9o-ano/)
- [Oriente Médio e seus conflitos — Planejamentos de Aula](https://planejamentosdeaula.com/prova-de-geografia-oriente-medio-e-seus-conflitos/)
- [Índice de avaliações do 9º ano — Suporte Geográfico](https://www.suportegeografico.com/p/provas-de-geografia-9-ano_8.html)
- [INEP, Ciências Humanas](https://download.inep.gov.br/educacao_basica/encceja/material_estudo/livro_estudante/ciencias_humanas_em_br.pdf#page=168), [IBGE, setor externo](https://anuario.ibge.gov.br/2024/agregados-macroeconomicos/setor-externo.html) e [ONU, história da questão da Palestina](https://www.un.org/unispal/history2/), para apoiar a validação de conteúdo.
As avaliações de terceiros servem para calibrar o nível, não como prova oficial ou banco copiado. Nenhuma atividade escolar avulsa veio junto do briefing.

## Estrutura
`src/engine.mjs` prova, correção e progresso; `src/global.mjs` e `src/oriente.mjs` banco e aulas; `src/main.mjs` telas; `src/styles.css` layout; `public/` ícones e manifesto; `sw-template.js` offline da web; `build.mjs` versão de produção; `montar-offline.mjs` HTML portátil; `tests/` testes; `TESTES.md` registro de verificações.
