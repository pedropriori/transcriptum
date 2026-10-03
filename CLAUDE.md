# Transcriptum — parte do ecossistema Infinitum

> Este repositório é uma **casa** do ecossistema Infinitum. A constituição (regras, fatos, onde cada coisa vive) está em `../../CLAUDE.md` (`Documents/Projects/Infinitum/CLAUDE.md`, que importa o `AGENTS.md` da raiz); leia-a primeiro — o Claude Code a carrega automaticamente por estar num diretório acima. Nada aqui a contradiz; se contradizer, a do pai vence.

**Antes de agir neste repo:** `whoami` → `get_context('transcriptum')` no MCP `infinitum-core`. É lá que estão estágio, próximo passo, tasks abertas, decisões vigentes e o que a última sessão fez — não em arquivos deste repo. Cedo, a cada mudança e ao fechar: `checkpoint` com `project_slug='transcriptum'` e o `conversation_id` que o brief do hook informa; o progresso das tasks vai em `task_updates` (`playbooks/checkpoint.md` na raiz).

Estágio rubedo: CLI de transcrição usado em produção (calls de cliente), com diarização. Mudanças aqui exigem os 60 testes passando antes de qualquer commit.
