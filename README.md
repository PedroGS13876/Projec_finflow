# FinFlow

Aplicativo web de controle financeiro para uso pessoal e empresarial.

## Funcionalidades

- Login e autenticação de usuários
- Cadastro de contas e categorias
- Lançamentos à vista, parcelados e fixos
- Controle de cartão de crédito por fatura
- Transferências entre contas e saldo por conta
- Painel com gráficos e filtro por mês
- Testes automatizados

## Tecnologias

Next.js 15 · TypeScript · React · Supabase (PostgreSQL) · Tailwind CSS

## Como rodar localmente

1. Clone o repositório e instale as dependências:

   ```
   git clone https://github.com/PedroGS13876/Projec_finflow.git
   cd Projec_finflow
   npm install
   ```

2. Crie um projeto no Supabase e aplique as migrações SQL do projeto.

3. Crie o arquivo `.env.local` com as chaves do seu Supabase:

   ```
   NEXT_PUBLIC_SUPABASE_URL=
   NEXT_PUBLIC_SUPABASE_ANON_KEY=
   ```

4. Rode o projeto:

   ```
   npm run dev
   ```

Testes: `npm test` · Verificação de tipos: `npm run typecheck`

## Screenshots

(adicionar prints do painel e dos lançamentos)

## Status

Em desenvolvimento. Próximas etapas: importação de extratos bancários, metas, relatórios e módulo empresarial.

## Autor

Pedro Garcia Schunck, estudante de Engenharia de Software.
