# 🤝 Guia de Contribuição — Automatiza-AI

Este guia explica o passo a passo para fazer uma alteração no projeto e enviá-la para a branch `main`, do clone até o Pull Request aprovado.

**Regra de ouro:** toda alteração, por menor que seja, nasce em uma branch nova. Ninguém faz commit direto na `main`.

---

## 1. Atualize sua branch `main` local

Antes de começar qualquer tarefa, garanta que está partindo da versão mais recente do projeto:

```bash
git switch main
git pull origin main
```

## 2. Crie uma branch para a sua tarefa

Crie a branch **antes** de editar qualquer arquivo, seguindo o padrão `prefixo/funcionalidade`:

```bash
git switch -c <prefixo>/<nome-da-tarefa>
```

O prefixo é o mesmo tipo usado nos commits (veja a seção 6). Os mais comuns:

| Prefixo | Quando usar | Exemplo |
|---|---|---|
| `feat/` | Nova funcionalidade | `feat/envio-de-relatorio` |
| `fix/` | Correção de bug | `fix/erro-ao-ler-planilha` |
| `docs/` | Alterações em documentação | `docs/instalacao-readme` |
| `chore/` | Configurações, scripts, dependências | `chore/ajuste-gitignore` |
| `refactor/` | Refatoração sem mudar o comportamento | `refactor/leitura-de-arquivos` |
| `test/` | Criação ou alteração de testes | `test/validacao-de-datas` |
| `style/` | Formatação e ajustes visuais | `style/formatacao-do-script` |

Regras do nome da branch:

- O prefixo é **obrigatório**.
- Use letras minúsculas e palavras separadas por hífen, sem espaços nem acentos.
- Uma branch por tarefa. Na dúvida entre dois prefixos, use o que melhor descreve a maior parte da mudança.

> **Esqueceu de criar a branch e já editou arquivos?** Sem problema: rode `git switch -c <prefixo>/<nome-da-tarefa>` antes do `git add`. As alterações vão junto para a nova branch.

## 3. Faça as alterações necessárias

Edite os arquivos do projeto normalmente no seu editor (VS Code, etc.).

## 4. Teste localmente antes de commitar

Rode o projeto como descrito no [README.md](./README.md) e confirme que a sua alteração funciona e que nada quebrou.

## 5. Adicione os arquivos alterados

Primeiro veja o que mudou:

```bash
git status
```

Depois adicione **cada arquivo pelo nome**:

```bash
git add <arquivo1> <arquivo2>
```

> Não use `git add .`. Listar os arquivos um por um evita enviar por engano algo que não deveria ir (ex: `.env` com senhas ou chaves reais).

Para conferir o que vai entrar no commit: `git diff --staged`.

## 6. Faça o commit seguindo o padrão de commits

Estrutura: `[emoji opcional] <tipo>: <descrição>`

- O **tipo é obrigatório**.
- O **emoji é opcional**. Use se quiser, não é necessário.

```bash
# com emoji (opcional)
git commit -m ":sparkles: feat: envio automático do relatório diário"

# sem emoji
git commit -m "feat: envio automático do relatório diário"
```

| Tipo | Uso | Emoji (opcional) |
|---|---|---|
| `feat` | Nova funcionalidade | ✨ `:sparkles:` |
| `fix` | Correção de bug | 🐛 `:bug:` |
| `docs` | Documentação | 📚 `:books:` |
| `style` | Formatação e ajustes visuais, sem mudar o comportamento | 💄 `:lipstick:` |
| `refactor` | Refatoração sem mudar o comportamento | ♻️ `:recycle:` |
| `perf` | Melhoria de desempenho | ⚡ `:zap:` |
| `test` | Criação ou alteração de testes | 🧪 `:test_tube:` |
| `build` | Arquivos de build e dependências | 📦 `:package:` |
| `chore` | Configurações, scripts, tarefas de manutenção | 🔧 `:wrench:` |
| `ci` | Integração contínua | 🧱 `:bricks:` |
| `cleanup` | Limpeza de código comentado ou sem uso | 🧹 `:broom:` |
| `remove` | Exclusão de arquivos ou funcionalidades | 🗑️ `:wastebasket:` |

Dicas: mensagem curta na primeira linha, uma mudança por commit. Lista completa de tipos e emojis: [iuricode/padroes-de-commits](https://github.com/iuricode/padroes-de-commits)

## 7. Envie a branch para o GitHub

Na primeira vez:

```bash
git push -u origin <prefixo>/<nome-da-tarefa>
```

Nos próximos envios da mesma branch, basta `git push`.

## 8. Abra o Pull Request

No GitHub, abra um Pull Request da sua branch para a `main`. Na descrição, explique:

- O que foi feito
- Por que foi feito
- Qualquer decisão relevante que quem revisa precisa saber

## 9. Peça revisão (Peer Review)

1. **O autor da branch não aprova o próprio PR.** Peça para a outra pessoa do projeto revisar e clicar em *Approve*.
2. Quem revisa confirma que a alteração foi testada e que não quebra a `main`.
3. Se pedirem mudanças, faça na mesma branch (passos 3 a 7) e o PR atualiza sozinho.

## 10. Merge e limpeza

Após a aprovação, faça o merge pelo GitHub. Depois, limpe o seu ambiente:

```bash
git switch main
git pull origin main
git branch -d <prefixo>/<nome-da-tarefa>
```

---

## Resumo da ordem dos comandos

```bash
git switch main                              # 1. vai para a main
git pull origin main                         #    e atualiza
git switch -c feat/minha-tarefa              # 2. cria a branch (ANTES de editar)
# ... edita os arquivos ...                  # 3.
git status                                   # 5. confere o que mudou
git add arquivo1 arquivo2                    #    adiciona pelo nome
git commit -m "feat: descrição curta"        # 6. commit com tipo obrigatório
git push -u origin feat/minha-tarefa         # 7. envia a branch
# 8. abre o Pull Request no GitHub, 9. pede revisão, 10. merge
```

**A `main` é protegida:** ela só recebe alterações por Pull Request. Push direto na `main` é bloqueado.