# Guia de Estudos com Pomodoro

Aplicação web para organizar os estudos com a técnica Pomodoro. Foi pensada para quem está se
preparando para o ENEM: as tarefas são separadas por matéria e prioridade, e o painel mostra quanto
já foi feito.

## Funcionalidades

- **Painel** com estatísticas, progresso por matéria e taxa de conclusão
- **Tarefas** com criação, edição, exclusão, matéria e prioridade (baixa, média e alta)
- **Timer Pomodoro** com tempos ajustáveis, ciclos, pausas e notificações
- Layout responsivo para computador, tablet e celular

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | Python 3.11, Flask, Flask-SQLAlchemy e Flask-CORS |
| Banco | SQLite (`src/database/app.db`) |
| Front-end | HTML, CSS e JavaScript, servidos pelo próprio Flask |

## Rodando localmente

```bash
git clone https://github.com/JoaoAntonio08/Pomodoro.git
cd Pomodoro
pip install -r requirements.txt
python src/main.py
```

Acesse `http://localhost:5000`.

## Estrutura

```
src/
├── main.py         # aplicação Flask
├── models/         # modelos do banco
├── routes/         # rotas da API
├── static/         # front-end
└── database/       # app.db (SQLite)
schema.sql          # esquema do banco
```

## Banco de dados

| Tabela | Conteúdo |
|---|---|
| `tarefas` | tarefas de estudo |
| `categorias` | matérias |
| `prioridades` | baixa, média e alta |
| `configuracoes_pomodoro` | tempos e ciclos do timer |

## Próximos passos

- Metas semanais e relatórios
- Integração com calendário
- Tema claro e escuro
- Backup e sincronização

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
