# Gestão de Faturas

Programa de computador (Windows) para registar as faturas de compra de uma empresa, com o documento anexado e o estado do pagamento.

## O que faz

- Regista faturas com fornecedor, datas, valor e documento em PDF ou imagem.
- Avisa quando a mesma fatura já existe para o mesmo fornecedor.
- Filtra por fornecedor, estado, método de pagamento e data, e exporta a lista em PDF.
- Resume os gastos por mês e os principais fornecedores.
- Guarda o histórico de alterações de cada fatura.
- Atualiza-se sozinho a partir das versões publicadas aqui.

## Tecnologias

React, TypeScript e Vite; Tauri; Supabase (base de dados, contas e ficheiros); Recharts.

## Correr no computador

Precisas de Node.js 20 ou mais recente. Para a versão de computador, também do Rust e das [dependências do Tauri](https://tauri.app/start/prerequisites/).

1. Cria um ficheiro `.env` na raiz com os dados do teu projeto Supabase:

   ```
   VITE_SUPABASE_URL=https://o-teu-projeto.supabase.co
   VITE_SUPABASE_ANON_KEY=a-tua-chave-anon
   ```

2. Instala e arranca:

   ```bash
   npm install
   npm run tauri dev
   ```

A base de dados precisa das tabelas `users`, `suppliers`, `invoices` e `invoice_events` e de um espaço de ficheiros `invoices`. A estrutura ainda não está neste repositório.

## Cópias de segurança

A base de dados e os ficheiros são copiados e cifrados todas as noites. O que fazer quando algo corre mal está em [RECUPERAR.md](RECUPERAR.md).
