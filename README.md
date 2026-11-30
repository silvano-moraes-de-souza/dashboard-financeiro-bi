<p align="center">
  <img src="docs/banner.svg" alt="Dashboard Financeiro BI" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-ETL-3776ab?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PostgreSQL-RPC%20%2B%20RLS-4169e1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Supabase-hosted%20Postgres-3ecf8e?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Flask-REST%20API-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/JavaScript-SPA-f7df1e?logo=javascript&logoColor=black" alt="JavaScript">
</p>

> O time financeiro fechava cada mês exportando relatórios do ERP para planilhas e conciliando duas empresas à mão. Este projeto substituiu isso por um pipeline de ETL, análises em SQL rodando dentro do PostgreSQL e um dashboard que a diretoria abre no navegador.

<table>
<tr>
<td align="center"><b>~60%</b><br/>menos tempo para fechar o mês</td>
<td align="center"><b>~80%</b><br/>dos relatórios recorrentes automatizados</td>
<td align="center"><b>2</b><br/>empresas consolidadas em uma visão</td>
<td align="center"><b>~7.900</b><br/>linhas de Python, SQL e JS</td>
</tr>
</table>

<sub>Os dois primeiros números foram medidos na implantação em produção da empresa, comparando o fechamento mensal antes e depois. Este repositório é a versão de estudo: credenciais e dados reais foram removidos, e as telas abaixo rodam com dados sintéticos de demonstração.</sub>

![Dashboard financeiro rodando com dados de demonstração](docs/screenshot-finance.png)

<details>
<summary>Dashboard de vendas</summary>

![Dashboard de vendas rodando com dados de demonstração](docs/screenshot-sales.png)

</details>

## O problema

Uma fabricante de cosméticos e produtos de limpeza opera duas empresas no mesmo ERP (Tiny ERP). Todo mês, vendas e notas eram exportadas das duas, tratadas em planilha e conferidas à mão. Os relatórios divergiam entre si, e a diretoria via os números consolidados dias depois do fim do mês.

## A solução

```mermaid
flowchart LR
    ERP[Tiny ERP<br/>REST API] -->|paginated pulls,<br/>retry + backoff| ETL[Python ETL]
    ETL --> SQ[(SQLite<br/>staging)]
    SQ -->|upsert via<br/>Supabase Data API| PG[(PostgreSQL<br/>Supabase)]
    PG --> RPC[RPC functions<br/>aggregations in SQL]
    PG --> V[Consolidated view<br/>security_invoker]
    RPC --> API[Flask API<br/>CSP, CORS allow-list]
    SQ --> API
    API --> UI[Dashboard SPA<br/>Finance · Sales · Map · Admin]
```

O ETL puxa mês a mês por empresa e verifica se um mês já foi carregado antes de buscar de novo, então uma reexecução depois de uma falha continua de onde parou. Os dados chegam primeiro ao SQLite, o que mantém o pipeline funcionando offline e dá uma cópia de staging para validar. Depois são sincronizados para o PostgreSQL no Supabase.

O trabalho pesado acontece no banco. Três funções RPC (`get_dashboard_completo`, `get_vendas_uf`, `get_vendas_volume`) recebem até uma dúzia de filtros opcionais (empresa, período, produto, cliente, estado, categoria, dia da semana) e devolvem JSON pronto para o gráfico, então o navegador nunca baixa linhas brutas.

## Destaques técnicos

| Área | O que foi feito |
|---|---|
| Extração resiliente | `safe_request` repete timeouts e erros de conexão com esperas crescentes, e recua 60 s em rate limit. Checagem de idempotência por mês antes de cada carga. |
| Normalização | Datas em vários formatos do ERP, CPF/CNPJ para tipo de pessoa (física ou jurídica), conversão de caixa para unidade, categorias e nomes de produtos mapeados entre as duas empresas. |
| Análises em SQL | Visão consolidada multiempresa mais funções RPC que agregam, ranqueiam clientes e filtram dentro do Postgres. |
| Segurança no banco | Views trocadas de `SECURITY DEFINER` para `security_invoker`, Row Level Security em 6 tabelas com políticas por tabela, todos os privilégios revogados do papel `anon` (`sql/security_emergency_fix.sql`). |
| Segurança na API | Content Security Policy, `X-Frame-Options: DENY` e uma allow-list de CORS em toda resposta. |
| Frontend | SPA em JavaScript puro com roteador próprio, login e páginas de Financeiro, Vendas, Mapa (vendas por estado) e Admin. |

## Como rodar

Com dados sintéticos de demonstração, sem precisar do ERP:

```bash
pip install -r requirements.txt
python scripts/db/seed_demo.py          # 2 empresas, 24 meses, ~6,5 mil linhas de venda
python api/server.py                    # http://localhost:5000, qualquer e-mail entra (auth de demo)
```

Contra o ERP:

```bash
pip install -r requirements.txt
cp .env.example .env                    # caminho do banco e tokens do ERP
python scripts/db/init_sqlite_schema.py
python scripts/etl/coleta_tiny.py       # carga a partir do ERP
python api/server.py                    # API + dashboard em http://localhost:5000
```

## Estrutura do projeto

```
api/          API Flask: /api/dados, /api/vendas, /api/mapa, /api/status
frontend/     SPA: roteador, auth, páginas de Financeiro, Vendas e Admin
scripts/etl/  extração do ERP e sincronização para o Supabase
scripts/db/   esquema SQLite, jobs de atualização e seed de dados de demonstração
sql/          migrations, funções RPC e o script de hardening de segurança
```

## Decisões de engenharia

| Decisão | Motivo |
|---|---|
| Staging em SQLite antes do Postgres | A API do ERP é lenta e tem rate limit. Uma cópia local faz com que uma falha na sincronização com a nuvem nunca obrigue uma nova extração, e os dados podem ser conferidos antes de publicados. |
| Agregar em SQL, não no Python nem no navegador | O dashboard envia filtros e recebe algumas centenas de números em vez de dezenas de milhares de linhas. |
| Row Level Security mais revogação do `anon` | O Supabase expõe as tabelas por uma API pública. Sem RLS, qualquer um com a URL do projeto e a anon key leria os dados de vendas. O script de hardening fecha isso. |
| Frontend em JavaScript puro | Poucas telas e nenhum build step, o que simplificou o deploy no servidor da empresa. |

## Versão de produção

A versão rodando na empresa foi além deste repositório: ETL incremental, PostgreSQL 16 com materialized views, Flask atrás de Nginx com SSL, tudo em Docker num VPS que eu administro.

## Limitações

- Sem testes automatizados nesta versão de estudo.
- Nada neste repositório agenda o ETL ou alerta falhas; ele é executado à mão ou por um agendador externo.
- Duas versões das funções RPC coexistem em `sql/`; `rpc_functions_v2.sql` é a atual.

## Autor

**Silvano Moraes de Souza**, Engenheiro de Software · Python, APIs, automação e dados em produção
[LinkedIn](https://www.linkedin.com/in/silvano-moraes-de-souza) · [Portfólio](https://silvanomsouza.vercel.app/) · [GitHub](https://github.com/silvano-moraes-de-souza)
