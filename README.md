# Uptime Monitor API

## Objetivo

Criar uma API responsável por monitorar a disponibilidade de sites e endpoints HTTP.

O sistema verifica periodicamente se uma URL está online e registra métricas para consulta posterior.

---

## Como funciona

O usuário cadastra uma URL.

O sistema executa verificações automáticas em intervalos configurados.

Cada verificação registra:

* Status HTTP
* Tempo de resposta
* Data da consulta
* Disponibilidade

As informações ficam armazenadas para geração de histórico e métricas.

---

## Fluxo

Cadastro da URL

↓

Agendamento da verificação

↓

Consulta HTTP

↓

Registro do resultado

↓

Consulta dos relatórios

---

## Funcionalidades

### Monitoramento

* Criar monitor
* Atualizar monitor
* Excluir monitor
* Executar monitor manualmente

### Histórico

* Visualizar histórico
* Consultar disponibilidade
* Consultar indisponibilidades

### Seeders

* Criar URLs de teste
* Popular banco

---

## Tecnologias

* Node.js
* TypeScript
* Express
* PostgreSQL
* Redis (futuro)

---

## Próximas melhorias

* Dashboard Web
* WebSocket
* Notificações por Discord
* Notificações por Telegram
* Notificações por E-mail
* Redis Queue
* Workers
