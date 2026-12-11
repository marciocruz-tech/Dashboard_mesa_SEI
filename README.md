# Painel de Consulta SEI — CGGP | Detran-SP

Dashboard estático (somente leitura) para consulta dos processos da Mesa SEI, com a mesma identidade visual do sistema local e abertura direta dos links do SEI-SP.

## Estrutura
- `index.html`: Interface estática com KPIs, filtros, busca rápida, link direto SEI e modal wide de detalhes.
- `dados.xlsx`: Planilha exportada do sistema local (`Baixar Excel (.xlsx)` com filtro **Todos os Processos**).
- `logo-detran.png`: Logo oficial do Detran-SP.

## Como publicar na Vercel (via GitHub)
1. Suba o conteúdo desta pasta (`dashboard_vercel`) para um repositório no GitHub.
2. Na Vercel, clique em **Add New Project**, selecione o repositório e clique em **Deploy** (não precisa de build command nem framework).

## Como atualizar os dados publicados
1. No sistema local, selecione **Todos os Processos** e clique em **Baixar Excel (.xlsx)**.
2. Substitua o arquivo `dados.xlsx` desta pasta pelo arquivo baixado.
3. Faça `git add dados.xlsx`, `git commit -m "Atualiza dados Mesa SEI"` e `git push` — a Vercel atualiza automaticamente.
