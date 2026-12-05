# Monitoramento básico do Linux

Monitorar o sistema ajuda a identificar consumo de recursos e entender o que está em execução.

## Uso de memória
```bash
free -h
```

## Espaço em disco
```bash
df -h
du -sh ~
```

## Processos
```bash
ps aux
top
```

## Tempo ligado e carga
```bash
uptime
```

## Informações do processador
```bash
lscpu
```

## Prática
1. Execute `free -h` e observe a memória disponível.
2. Execute `df -h` e identifique a partição principal.
3. Execute `uptime` e observe o tempo ligado.
4. Abra `top`, observe os processos e saia com a tecla `q`.

Registre data, comando e o que você observou. Não encerre processos desconhecidos apenas por parecerem consumir muitos recursos.
