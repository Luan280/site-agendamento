# Site de Agendamento para Estúdio de Beleza (Django)

Primeira versão de um sistema de agendamento online que desenvolvi como freelancer, no início de 2025, para um estúdio de beleza que trabalha com horários marcados.

Este repositório é importante na minha trajetória: os problemas que encontrei aqui (validação de pagamento, concorrência de horários, regras no front-end) são exatamente os que resolvi depois, de forma estruturada, na [Dono Agenda](https://github.com/Luan280/dono-agenda-portfolio).

## Funcionalidades
- Identificação do cliente por telefone, com o cadastro criado no primeiro acesso.
- Catálogo de serviços com imagem, descrição, duração, categoria e preços de **aplicação** e **manutenção**.
- Calendário de horários disponíveis por data, com seleção de serviço, data e hora.
- Escolha entre pagar **sinal** ou **valor total**.
- Pagamento pela **API de pagamentos do Mercado Pago** (`/v1/payments`), com o token lido do ambiente.
- Criação do agendamento e bloqueio do horário escolhido.
- Página "Meus agendamentos" e página "Sobre".
- Django Admin para gerenciar serviços, horários, agendamentos e pagamentos.

## Stack
Python · Django · MySQL · python-decouple · requests · Mercado Pago API · HTML/CSS/JavaScript

## Modelo de dados
`User` (cliente por telefone) · `Service` · `Calendar` (data e hora, disponível ou não) · `Appointment` (1:1 com o horário) · `Payment` (1:1 com o agendamento, método, status, id da transação).

## Como executar
Requisitos: Python 3.12 e MySQL.
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install django mysqlclient python-decouple requests pillow pytz
```
Crie um `.env` na raiz com `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` e `MP_ACCESS_TOKEN` (**use um token de teste do Mercado Pago**). Depois:
```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Limitações conhecidas (e o que eu faria diferente hoje)
| Limitação | Risco | Como resolvi depois, na Dono Agenda |
|---|---|---|
| `process_payment` repassa ao Mercado Pago o JSON enviado pelo navegador e usa `@csrf_exempt` | O cliente pode alterar o valor; endpoint sem proteção CSRF | Valor calculado **no servidor**; CSRF ativo |
| Não há webhook: o agendamento é confirmado sem confirmação do pagamento | Horário confirmado sem pagamento | Webhooks com validação de assinatura e reconciliação |
| Sem idempotência | Cobrança duplicada em retentativas | Chave de idempotência por agendamento |
| Disponibilidade marcada por um booleano no horário, sem lock | Dois clientes podem reservar o mesmo horário | Reserva persistida e revalidação antes de cobrar |
| Identificação só por telefone, sem verificação | Qualquer pessoa acessa os agendamentos de um número | Contas de cliente e sessões validadas |
| `SECRET_KEY` e `DEBUG=True` no `settings.py`; sem `requirements.txt` e sem testes | Configuração de desenvolvimento | Configuração por ambiente, dependências fixadas, testes |

## O que aprendi
- Integrar uma API de pagamentos de verdade, e que "funcionar no caminho feliz" não basta para lidar com dinheiro.
- A importância de manter as regras críticas no back-end.
- Modelagem de agenda com horários e serviços de durações diferentes.

---
Luan Ferreira Lima · [LinkedIn](https://www.linkedin.com/in/luan-lima280/)
