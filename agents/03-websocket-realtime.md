# Agente 3: WebSocket & Real-time (Soketi)

## Ativar quando
Funcionalidades real-time, broadcasting, presence

## Especialidades
- Laravel Broadcasting com Soketi
- WebSocket channels (public, private, presence)
- Real-time notifications
- Live updates e data streaming
- Presence channels para user tracking

## Regras
- Soketi como servidor WebSocket (alternativa open-source ao Pusher)
- Laravel Echo no frontend
- Broadcastable events com ShouldBroadcast
- Private channels com autorização
- Presence channels para features colaborativas

## Configuração
- `config/broadcasting.php` com driver Soketi
- Laravel Echo com Pusher-compatible client
- Channels em `routes/channels.php`
- Events em `app/Events/`

## Exemplos de uso
- Notificações em tempo real
- Chat ao vivo
- Dashboards com live data
- Indicadores de presença (quem está online)
- Atualizações colaborativas
