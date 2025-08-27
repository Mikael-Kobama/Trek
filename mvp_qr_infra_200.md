
# 📱 MVP - Infraestrutura de Gestão de Aparelhos via QR Code

Este documento descreve toda a **infraestrutura de software e lógica de negócio** para um MVP de gerenciamento de aparelhos (ex.: celulares) utilizando **QR Codes** para registrar e monitorar acessos.  
O sistema foi projetado para suportar **até 200 aparelhos** sem custo financeiro, usando apenas ferramentas gratuitas.

---

## 🎯 Objetivos do Projeto
- Identificar e registrar aparelhos via QR Code único.
- Permitir leitura em pontos de controle (entrada, saída, check-in).
- Armazenar histórico de acessos.
- Dashboard administrativo para acompanhar movimentações.
- Escalável até 200 dispositivos no MVP (sem custos).

---

## 🏗️ Arquitetura Geral
1. **Cadastro do Aparelho**
   - O administrador registra manualmente ou via API um novo aparelho no sistema.
   - O sistema gera um **UUID único** para o aparelho.
   - O QR Code é criado a partir desse UUID e entregue (em PDF, imagem ou impresso).

2. **Leitura do QR Code**
   - O QR Code é escaneado por um leitor ou aplicativo mobile simples.
   - O leitor envia uma requisição **HTTP/HTTPS** para a API com o `UUID` do aparelho.

3. **API de Backend**
   - Desenvolvida em **Node.js (Express)**.
   - Responsável por autenticar, registrar logs, e retornar status do aparelho.
   - Endpoints principais:
     - `POST /register-device` → Cadastra novo aparelho.
     - `POST /scan` → Registra leitura de QR Code.
     - `GET /devices` → Lista aparelhos e status.
     - `GET /logs` → Histórico de acessos.

4. **Banco de Dados**
   - **PostgreSQL (Supabase free tier)**.
   - Tabelas principais:
     - `devices (id, uuid, nome, descricao, criado_em, status)`
     - `logs (id, device_id, timestamp, local, usuario_leitor)`
     - `users (id, nome, email, senha_hash, role)`

5. **Dashboard Web**
   - Desenvolvido em **React (Vercel free)**.
   - Funcionalidades:
     - Login de administrador/usuário.
     - Cadastro e visualização de aparelhos.
     - Visualização de logs (com filtros de data, local e aparelho).
     - Exportação de relatórios (.csv, .xlsx).

6. **Gerenciamento de Usuários**
   - Usuários podem ter papéis diferentes: `admin`, `leitor`, `visualizador`.
   - Controle de permissões aplicado no backend.

7. **Logs e Auditoria**
   - Cada leitura de QR gera log com:
     - Hora exata (UTC).
     - Local (se configurado no leitor).
     - Usuário responsável pela leitura.
   - Logs podem ser exportados para auditoria.

---

## 🔄 Fluxo Detalhado
1. **Cadastro do aparelho**
   - Admin cria registro → API gera `UUID` → QR Code é gerado e salvo.
   - QR Code pode ser impresso ou exibido no próprio dispositivo.

2. **Leitura de QR Code**
   - Dispositivo leitor (smartphone ou leitor USB) captura código.
   - Envia `UUID` → API valida no banco.
   - API registra log no PostgreSQL e responde:
     - ✅ Se aparelho está registrado.
     - ❌ Se aparelho não existe.

3. **Registro de Logs**
   - Estrutura mínima do log:
     ```json
     {
       "device_id": "UUID",
       "timestamp": "2025-08-27T19:00:00Z",
       "local": "Porta 1",
       "usuario_leitor": "Admin-01"
     }
     ```

4. **Dashboard**
   - Páginas principais:
     - **Login**
     - **Aparelhos** → Listagem, cadastro, status.
     - **Logs** → Histórico filtrável.
     - **Relatórios** → Exportação.

---

## ⚙️ Ferramentas Utilizadas
- **Backend** → Node.js + Express (deploy: Render/Railway free).
- **Banco de Dados** → PostgreSQL (Supabase free tier).
- **Frontend/Dashboard** → React.js (deploy: Vercel free).
- **QR Codes** → Biblioteca `qrcode` (Node.js) ou `react-qr-code`.
- **Autenticação** → JWT + bcrypt para hash de senhas.
- **Logs Avançados** → Winston (Node.js) + exportação CSV/Excel.

---

## 📊 Escalabilidade (até 200 aparelhos)
- PostgreSQL suporta tranquilamente **milhares de registros de log**.
- API pode atender até **10k requests/mês** sem custo em Render/Railway.
- Dashboard com paginação evita sobrecarregar o navegador.

---

## 📌 Lógica de Negócio Adicional
- **Alertas em tempo real** → WebSocket ou polling simples (ex.: aparelho que não acessa há X dias).
- **Regras de bloqueio** → Se aparelho não é registrado em 30 dias, mudar `status` para "inativo".
- **Auditoria** → Usuários que tentam acessar QR inválido são logados para análise.
- **Relatórios externos** → Exportação para planilhas ou integração com Google Sheets API.
- **Backup de DB** → Automático pelo Supabase free.
- **Segurança** →
  - Comunicação HTTPS obrigatória.
  - Senhas salvas apenas como hash.
  - QR Codes baseados em UUID (difíceis de prever).

---

## 🚀 Etapas do MVP
1. Configurar PostgreSQL no Supabase.
2. Subir API em Node.js (Render/Railway).
3. Criar dashboard React (Vercel).
4. Implementar autenticação básica (JWT).
5. Gerar QR Codes e associar aparelhos.
6. Registrar logs de leitura.
7. Visualizar relatórios no dashboard.
8. Testar com até 200 aparelhos ativos.

---

## ✅ Próximos Passos (Evolução além do MVP)
- Implementar **app mobile** para leitura de QR (React Native ou Expo).
- Adicionar **geolocalização** aos logs (usando GPS do celular).
- Criar **painel de alertas automáticos** (emails ou push notifications).
- Expandir para **>200 aparelhos** com plano pago do Supabase.
- Adicionar **machine learning** para prever uso irregular ou fraudes.

---

📌 Este documento cobre tanto a **infraestrutura técnica** quanto as **regras de negócio internas e externas** para um MVP funcional, seguro e escalável até 200 aparelhos sem custos financeiros.
