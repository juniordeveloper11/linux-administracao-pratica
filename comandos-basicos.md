# Comandos básicos do Linux

Este guia reúne comandos iniciais para navegar pelo sistema e consultar arquivos.

## Onde estou?
```bash
pwd
```
Mostra o diretório atual.

## Listar arquivos
```bash
ls
ls -lah
```
O segundo formato inclui arquivos ocultos e detalhes como permissões e tamanhos.

## Navegar entre diretórios
```bash
cd /etc
cd ..
cd ~
```

## Criar diretório e arquivo
```bash
mkdir laboratorio
cd laboratorio
touch anotacoes.txt
```

## Ler arquivos de texto
```bash
cat anotacoes.txt
less /etc/os-release
```

## Identificar o sistema
```bash
hostnamectl
cat /etc/os-release
uname -r
```

## Ajuda
```bash
comando --help
man ls
```

**Prática:** execute os comandos, anote o que cada um faz e registre a saída que considerar importante.
