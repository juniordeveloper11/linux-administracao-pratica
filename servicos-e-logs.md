# Serviços e logs no Linux

Serviços são programas que podem funcionar em segundo plano. Logs registram eventos e ajudam na investigação de problemas.

## Consultar o estado de um serviço
```bash
systemctl status cron
```

## Listar serviços em execução
```bash
systemctl list-units --type=service --state=running
```

## Consultar logs do sistema
```bash
journalctl -n 30
```

## Consultar logs de um serviço
```bash
journalctl -u cron -n 30
```

## Acompanhar logs em tempo real
```bash
journalctl -f
```
Para sair, pressione `Ctrl+C`.

## Prática segura
1. Consulte o estado do serviço `cron`.
2. Veja as últimas 30 mensagens do sistema.
3. Consulte as últimas mensagens do serviço `cron`.
4. Anote mensagens importantes e seus horários.

**Observação:** use `sudo` somente quando necessário e entenda o comando antes de executá-lo.
