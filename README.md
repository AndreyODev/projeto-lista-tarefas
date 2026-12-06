# Projeto Lista de Tarefas

Aplicação web de lista de tarefas feita com HTML, CSS e JavaScript puros, sem frameworks nem build.

## Funcionalidades

- Adicionar uma tarefa pelo botão "Adicionar" ou pela tecla Enter (campos vazios são ignorados)
- Marcar e desmarcar uma tarefa como concluída ao clicar nela; as concluídas vão para o fim da lista
- Remover uma tarefa pelo botão "Deletar"

As tarefas existem apenas na página aberta: não há persistência, então são perdidas ao recarregar.

## Estrutura

```text
.
├── index.html
├── css/style.css
└── js/controle.js   # Adicionar, marcar e deletar tarefas
```

## Como executar

Não há dependências para instalar. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`. Os ícones vêm do [Material Design Icons](https://pictogrammers.com/library/mdi/), carregado por CDN (jsDelivr), portanto é preciso acesso à internet para exibi-los.

## Tecnologias

HTML5, CSS3 e JavaScript.
