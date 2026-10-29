# Se correr mal

Guia para os dias maus. Do mais provável para o menos provável.

**Antes de mexer em seja o que for:** vai ao GitHub → **Actions** → **Cópia de segurança**
→ **Run workflow**. Fica com uma cópia do estado atual, mesmo que esteja estragado. Se a
reposição correr mal, ainda se volta atrás.

---

## O que é copiado

Todas as noites às 04:00 (03:00 no inverno), o GitHub copia:

- **a base de dados**: faturas, fornecedores e tudo o resto do esquema `public`;
- **os ficheiros das faturas**: os PDFs e as imagens do balde `invoices`.

Fica tudo num só ficheiro trancado com a palavra-passe `COPIA_PASSWORD`. As cópias ficam
**7 dias** em Actions → Cópia de segurança, uma execução por dia.

**Não** são copiadas as contas de acesso (Authentication → Users).

---

## 1. Apagaram uma fatura ou um fornecedor por engano

**Se foi há pouco e é pouca coisa:** volta a criar à mão. É mais rápido e não mexe no
resto.

**Se foi muita coisa:** repõe uma cópia. Perde-se o que foi feito desde essa cópia, por
isso aponta primeiro o que foi lançado entretanto.

Ver **"Como repor a cópia"**, mais abaixo.

---

## 2. A base de dados está estragada ou a app dá erros por todo o lado

1. Confirma que não é só a internet: abre outro site no mesmo PC.
2. Vê se o Supabase está em baixo: <https://status.supabase.com>.
3. Vê se o projeto não está **pausado** (acontece ao fim de 7 dias sem uso): entra em
   <https://supabase.com/dashboard>, abre o projeto e, se aparecer "Paused", carrega em
   **Restore**. Demora uns minutos e não se perde nada.
4. Se não for nada disto, repõe a cópia.

---

## Como repor a cópia

No GitHub → **Actions** → **Repor a cópia de segurança** → **Run workflow**. Na primeira
caixa, escreve **REPOR**. Demora 2 a 3 minutos.

**Qual cópia é usada:** se deixares a segunda caixa vazia, usa a **mais recente**. Atenção:
se o problema aconteceu ontem, a cópia desta noite já o traz. Nesse caso, em Actions →
Cópia de segurança, abre a execução do dia que queres e copia o número que aparece no
endereço da página (`…/actions/runs/`**`123456789`**). Põe esse número na segunda caixa.

O que faz:

- apaga os dados de todas as tabelas e põe-nos como estavam na cópia;
- volta a pôr no balde os ficheiros das faturas que estavam na cópia.

O que **não** toca: a estrutura das tabelas, as proteções de acesso, as contas de acesso
(continuam todas, com as mesmas palavras-passe) e os ficheiros que entretanto foram para o
balde.

Se a reposição dos dados falhar, a base de dados **fica como estava**: não fica a meio.

No fim, a página mostra uma tabela "Na cópia / Reposto". Se alguma linha disser
`DIFERENTE`, não ignores: guarda o texto e pede ajuda.

---

## 3. O programa não abre ou não atualiza

Descarrega o instalador mais recente de
<https://github.com/Dinispg10/GestaoFaturas/releases/latest> e instala por cima. Não se
perde nada: os dados estão todos no Supabase.

---

## 4. O projeto Supabase foi apagado

O pior caso. A cópia tem os dados e os ficheiros todos, mas o endereço e as chaves mudam,
por isso a app tem de ser lançada outra vez. Este caso não tem botão: **pede ajuda**. Em
resumo, o que é preciso fazer:

1. Criar um projeto novo no Supabase (palavra-passe da base de dados só com letras e
   números) e um balde `invoices`.
2. Abrir a cópia (ver abaixo) e repor a estrutura e os dados com
   `pg_restore --no-owner --no-privileges -d "<ligação>" base.dump`.
3. Atualizar os segredos no GitHub (ver abaixo) e correr **Repor a cópia de segurança**
   para trazer os ficheiros.
4. Criar de novo as contas (**Authentication → Users**).
5. Atualizar o `.env.local` e lançar uma versão nova, para o programa passar a falar com o
   projeto novo.

---

## 5. Perdeste a palavra-passe das cópias (`COPIA_PASSWORD`)

As cópias antigas deixam de se poder abrir; não há volta a dar. Escolhe uma nova em
**Settings → Secrets and variables → Actions** e corre uma cópia à mão nesse dia. A partir
daí, as novas abrem com essa.

---

## Abrir uma cópia no computador

Para ver uma fatura antiga sem repor nada. Em Actions → Cópia de segurança, abre a
execução do dia e descarrega o ficheiro em **Artifacts**. Descompacta o `.zip` e, no Git
Bash:

```sh
gpg --decrypt gestaofaturas-AAAA-MM-DD.tar.gz.gpg | tar -xz
```

Pede a `COPIA_PASSWORD` e cria uma pasta `copia/` com:

- `ficheiros/`: os PDFs e as imagens das faturas;
- `base.dump`: a base de dados (abre-se com `pg_restore`).

Apaga a pasta quando acabares: lá dentro está tudo **sem** proteção.

---

## Segredos no GitHub

Em **Settings → Secrets and variables → Actions**:

| Segredo | Onde se vai buscar |
| --- | --- |
| `SUPABASE_DB_URL` | Supabase → **Connect** → **Session pooler** (troca `[YOUR-PASSWORD]` pela palavra-passe da base de dados, sem os `[ ]`) |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → **Project Settings → API Keys** → `service_role` (secret) |
| `COPIA_PASSWORD` | Inventada por ti. Guarda-a num gestor de palavras-passe |
| `VITE_SUPABASE_URL` | Já existe (é usado para lançar versões) |

A `SUPABASE_SERVICE_ROLE_KEY` abre tudo no Supabase: **nunca** a ponhas no `.env.local`
nem na app, só aqui.

---

## Se as cópias pararem sozinhas

O GitHub **desliga as tarefas agendadas** de um repositório público ao fim de 60 dias sem
nenhum commit. Se isso acontecer, aparece um aviso em Actions → Cópia de segurança, com um
botão **Enable workflow**. Carrega lá e corre uma cópia à mão.

---

## O que nunca se perde

- **Os dados e os ficheiros das faturas** estão no Supabase e há uma cópia por dia, dos
  últimos 7 dias.
- **O programa** está no GitHub, versão a versão, e reinstala-se a qualquer momento.
- **A chave que assina as atualizações** (`TAURI_SIGNING_PRIVATE_KEY`) está no `.env.local`
  do computador de desenvolvimento e nos segredos do GitHub. Se se perder, as apps
  instaladas deixam de aceitar atualizações e é preciso reinstalar à mão em cada PC.
  Guarda-a num sítio seguro (por exemplo, num gestor de palavras-passe).
