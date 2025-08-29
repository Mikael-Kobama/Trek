# 📄 Proposta do Projeto: QRGuard

## 🎯 Objetivo
Criar um MVP para monitoramento de aparelhos utilizando QR Codes como meio de autenticação temporária e vinculação.

## 📌 Descrição Geral
- Usuário cria uma conta no app.
- Limite inicial: até **100 aparelhos vinculados** por conta (plano gratuito).
- Cada aparelho gera um **QR Code temporário** (contendo ID, hash, timestamp).
- O **aparelho principal** do usuário lê o QR e realiza o vínculo.
- Registro de evento: hora, local (GPS do aparelho), e responsável pela leitura.
- Configuração de **alertas de tempo/distância** via app.
- Histórico acessível via **site web** ou app.
- MVP 100% em camadas gratuitas para validação.

## 🔧 Ferramentas
- **Backend**: Node.js + TypeScript + Express (Render Free Tier)
- **Banco de Dados**: Supabase (PostgreSQL)
- **Frontend Web**: Next.js (Vercel Free Tier)
- **Mobile App**: React Native (Expo)
- **Autenticação**: Supabase Auth (gratuito)
- **Notificações Push**: Expo Push Notifications (gratuito)
- **Mapas**: Leaflet.js (web), Expo Location (mobile)

## 📊 Casos de Uso
1. **Cadastro de usuário** → cria conta gratuita (até 100 aparelhos).
2. **Aparelho secundário** → gera QR code único.
3. **Aparelho principal** → lê o QR, vincula e registra evento.
4. **Sistema** → salva no banco: `user_id`, `device_id`, `responsável`, `hora`, `localização`.
5. **Usuário** → configura alerta de tempo/distância.
6. **Sistema** → dispara push notification em caso de anomalia.
7. **Usuário** → acessa histórico via app/web.

## 🚀 Escalabilidade
- MVP limitado a **200 aparelhos ativos por conta** para testes.
- Escala futura com planos pagos (ex: 500 / 1000 aparelhos, alertas avançados).

