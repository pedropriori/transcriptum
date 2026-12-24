# Transcriptum

CLI que transcreve áudio e vídeo pela AssemblyAI: um lote de áudios do WhatsApp ou uma gravação de reunião, com a fala de cada pessoa separada. Está em uso real. **O repositório é público.**

## Comece aqui

1. O que fazer está nas issues deste repositório.
2. Uso, opções e formatos de saída estão no `README.md`.

## Mapa

| Caminho | O que mora ali |
| --- | --- |
| `transcribe.py` | Os comandos e o menu interativo |
| `src/transcriber.py` | Escolha dos arquivos, extração do áudio e chamada à AssemblyAI |
| `src/config.py`, `config.yaml` | A configuração e os valores padrão |
| `src/exporters/` | Um arquivo por formato de saída. Registre o novo em `__init__.py` |

Fora do git: `.env`, `input/` e `outputs/`.

## Comandos

| Tarefa | Comando | Nota |
| --- | --- | --- |
| Testes | `python -m pytest -q` | Não chama a AssemblyAI |
| Ver a configuração | `python transcribe.py config show` | Não gasta nada |
| Transcrever uma gravação | `python transcribe.py run --input "<arquivo>" --speakers --formats md --yes` | **Paga:** envia o áudio à AssemblyAI |

Use o Python da `.venv`, se ela existir. Não há lint nem checagem de tipos configurados.

## Limites

- Peça o sim antes de: qualquer `run`. Ele gasta crédito e envia o áudio a um serviço externo.
- Nunca versione áudio, transcrição, chave ou nome de pessoa. Isso vale para `config.yaml`, testes, issues e mensagens de commit.

## Armadilhas

- **Não edite `config.yaml` para uma execução.** Ele é versionado, e o caminho de entrada pode levar o nome de alguém. Passe `--input`.
- **`run` sem opção nenhuma abre um menu** e fica esperando uma pessoa. Em agente ou script, use `--yes`.
- **Pasta só lê `.ogg`.** Outros formatos entram um por vez, com o caminho do arquivo. Vídeo precisa do `ffmpeg` no PATH.
- **O resultado só é gravado no fim do lote.** Se o programa cair antes, a transcrição já paga não fica no disco. Divida lote grande.
- **Fixe o idioma em `pt`.** Com `auto`, português já virou romeno.

## Antes de entregar

- Todos os testes passam antes de qualquer commit.
- Opção ou formato novo entra no `README.md` na mesma mudança.
- Diga se testou com áudio real ou só com os testes.
