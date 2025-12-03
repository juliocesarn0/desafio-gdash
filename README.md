# Desafio GDASH 2025/02

Aplicação full-stack para monitoramento de dados climáticos, fila de processamento e dashboard com insights de IA.

## 🎯 Objetivo

- Coletar dados climáticos com Python
- Enviar os dados para uma fila (RabbitMQ ou Redis)
- Consumir os dados com um worker em Go
- Enviar para uma API em NestJS
- Persistir em MongoDB
- Exibir em um frontend React (Vite + Tailwind + shadcn/ui)
- Gerar insights de IA com base nos dados meteorológicos

## 🧩 Stack

- **Frontend:** React, Vite, TypeScript, TailwindCSS, shadcn/ui
- **Backend:** NestJS, MongoDB
- **Fila / Worker:** Go + RabbitMQ (ou Redis)
- **Coleta de dados:** Python
- **Infra:** Docker + Docker Compose

## 📂 Estrutura inicial

```text
/frontend           # React + Vite + Tailwind + shadcn/ui
/backend            # NestJS + MongoDB
/python-collector   # Serviço Python para coletar dados de clima
/go-worker          # Worker em Go que consome a fila e envia para a API
/docker             # Arquivos de infra, docker-compose, configs
```
