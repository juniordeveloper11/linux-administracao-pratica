# Usuários e permissões

No Linux, usuários e grupos ajudam a controlar quem pode acessar arquivos e executar tarefas.

## Identificar o usuário atual
```bash
whoami
id
groups
```

## Consultar permissões
```bash
ls -l
```
Exemplo de permissão: `-rw-r--r--`.

- O primeiro bloco após o tipo representa o proprietário.
- O segundo representa o grupo.
- O terceiro representa os demais usuários.
- `r`: leitura; `w`: escrita; `x`: execução.

## Criar um arquivo de teste
```bash
touch arquivo-teste.txt
ls -l arquivo-teste.txt
```

## Alterar permissões do arquivo de teste
```bash
chmod 600 arquivo-teste.txt
ls -l arquivo-teste.txt
```
Com `600`, o proprietário tem leitura e escrita; grupo e demais usuários não têm permissões.

## Atenção
Pratique em arquivos criados no seu laboratório. Evite alterar permissões de arquivos do sistema sem entender o impacto.
