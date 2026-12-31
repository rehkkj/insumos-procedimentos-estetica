# Gestão Estética

Sistema completo para clínica de estética, em um único `index.html` (sem backend, sem login, dados salvos no navegador):

- **Início** — agendamentos de hoje, próximos atendimentos e resumo do mês
- **Agenda** — agendar cliente + procedimento + data/hora, concluir, cancelar, reabrir, editar e excluir
- **Clientes** — cadastro com telefone/WhatsApp, e-mail e observações, busca e histórico de atendimentos
- **Procedimentos** — cadastro com preço cobrado e insumos vinculados (quantidade usada por sessão)
- **Insumos** — valor e quantidade da embalagem, custo por unidade calculado automaticamente; cada insumo pode estar vinculado a 1 ou mais procedimentos
- **Custos** — custo de insumos por procedimento e margem sobre o preço
- **Financeiro** — entradas dos atendimentos concluídos, custo de insumos e lucro (mês atual ou todo o período)
- Exportar/importar backup em JSON (backups antigos, só com insumos/procedimentos, também são aceitos)

Visual executivo e slim em grafite + dourado champanhe. Identidade visual definitiva ainda será aplicada.

## Uso

Abra o site publicado ou o arquivo `index.html` em qualquer navegador.
